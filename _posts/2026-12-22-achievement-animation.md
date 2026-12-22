---
layout: post
comments: true
title: "Achievement unlocked - celebration animation in SwiftUI"
categories: article
tags: [iOS, swift, SwiftUI, animation, Canvas, TimelineView]
excerpt_separator: <!--more-->
comments_id: 128

author:
- kyryl horbushko
- another world
- 🇺🇦 Ukraine 🇺🇦
---

In the [previous article]({% post_url 2026-12-21-draw-in-the-canvas %}) we drew badges for achievements, fully with code. But a badge that silently appears in a list is boring. The user did something for it - so let's celebrate.
<!--more-->

This is how it looks:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/rare.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/rare.gif" alt="achievement unlocked" width="240"/>
</a>
</div>
<br>
<br>

This animation works in 2 of my apps - [Yomori](https://yomoriapp.github.io) and [Coffee Mania]({% post_url 2023-12-01-coffee-mania %}). No images, no video, no libraries - only SwiftUI.

Is it needed? The app works without it. But I like the idea of [100 + 1]({% post_url 2021-10-10-real-world-animation %}) - to do a bit more than expected. And this is exactly that "+ 1".

The plan:

1. **What we build**
2. **2 ways to animate**
3. **Animation, step by step**
4. **In a real app**
5. **Pitfalls**

## What we build

It looks complex, but as usual, we can divide it into simple parts. Here is the same animation, with all layers separated:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/layers.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/layers.gif" alt="layers of the animation" width="300"/>
</a>
</div>
<br>
<br>

From back to front:

- **dim** - makes the app behind darker
- **confetti** - falls behind the card, only for rare achievements
- **card** - text and background
- **glow** - light behind the badge
- **sparks** - fly from the center
- **badge** - the main hero

All of them start together, but live for a different time (in seconds):

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/timeline.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/timeline.png" alt="duration of each layer" width="400"/>
</a>
</div>
<br>
<br>

The badge appears fast, because the user should see it at once. Everything else is a decoration, and it goes away on its own.

## 2 ways to animate

Before the code, one idea that is important for everything below. In SwiftUI we can animate in 2 ways.

**By state.** I say where to start and where to finish, SwiftUI draws everything in between. "The scale was 0.3, now it's 1, do it in half a second". This is good for one element: a badge, a glow, a card.

**By time.** I get the current time and calculate the whole picture for this moment. "0.4 seconds have passed, so the piece #17 is here, and it's rotated by this angle". This is good for a lot of small elements: sparks, confetti.

The first way is much simpler, so use it when u can. For 60 pieces of confetti, it means 60 views with their own states, and here the second one wins.

> If SwiftUI animations are new for u, start from [the introduction]({% post_url 2020-12-23-swiftUI-animation %}).

## Animation, step by step

> I added comments to the snippets, so u can see what each line does. The real files have far fewer of them.

I use `BadgeView` from the previous article, so here it's just a view with a size.

### Step 1 - Reveal the badge

The badge appears small and slightly rotated, and then jumps to its normal state:

{% highlight swift %}
struct BadgeReveal: View {
  let badge: Badge
  let animation: Animation

  // false - the first frame, before the animation
  @State private var isRevealed = false

  var body: some View {
    BadgeView(badge: badge, size: 140)
      .scaleEffect(isRevealed ? 1 : 0.3)
      .rotationEffect(isRevealed ? .zero : .degrees(-12))
      .onAppear {
        // everything that depends on isRevealed will be animated
        withAnimation(animation) {
          isRevealed = true
        }
      }
  }
}
{% endhighlight %}

Why not just set `isRevealed = true` from the beginning? An animation is a way from one value to another. If the value is never changed, there is nothing to animate. So the view should appear with `false`, and only then, in `onAppear`, we change it.

The last question - which animation to use. Compare:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/reveal.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/reveal.gif" alt="easeOut and spring" width="400"/>
</a>
</div>
<br>
<br>

{% highlight swift %}
column("easeOut", animation: .easeOut(duration: 0.5))
column("spring", animation: .spring(response: 0.5, dampingFraction: 0.6))
{% endhighlight %}

`easeOut` just stops at the end. `spring` goes a bit further than needed and returns back, like a real object on a real spring. For a celebration, this is much better.

- `response` - how fast the spring is, in seconds. Less is faster
- `dampingFraction` - how fast it calms down. `1` - without a bounce, `0` - never stops

> Values like `0.3`, `-12` and `0.6` are not calculated from anything. Change them and play - this is the best part of the job ;].

### Step 2 - Add a glow

The glow is a circle with a gradient, from a color to nothing:

{% highlight swift %}
struct Glow: View {
  let color: Color

  var body: some View {
    Circle()
      .fill(RadialGradient(
        // .clear at the end, so there is no visible edge
        colors: [color.opacity(0.75), .clear],
        center: .center,
        startRadius: 10,
        endRadius: 120
      ))
      .frame(width: 240, height: 240)
  }
}
{% endhighlight %}

> The first idea here can be `blur`. It also works, but the system has to process each pixel together with its neighbours. The gradient gives almost the same picture, and it's cheaper.

Now place it behind the badge and connect to **the same** state:

{% highlight swift %}
ZStack {
  Glow(color: badge.palette.glow)
    .scaleEffect(isRevealed ? 1 : 0.4)
    .opacity(isRevealed ? 1 : 0)
  BadgeView(badge: badge, size: 140)
    .scaleEffect(isRevealed ? 1 : 0.3)
    .rotationEffect(isRevealed ? .zero : .degrees(-12))
}
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/glow.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/glow.gif" alt="badge with a glow" width="250"/>
</a>
</div>
<br>
<br>

One `Bool` moves 4 values in 2 views, and they are always in sync. No timers, no delays.

### Step 3 - Sparks

Here we switch to the second way - by time. We need 2 tools:

- [`TimelineView`](https://developer.apple.com/documentation/swiftui/timelineview) - calls our code again and again, and gives us the current time
- [`Canvas`](https://developer.apple.com/documentation/swiftui/canvas) - draws the picture for this time

{% highlight swift %}
struct SparkBurst: View {
  let start: Date
  let count: Int
  let color: Color
  var lifetime: Double = 1.1

  var body: some View {
    // .animation - update as often as the screen can do it
    TimelineView(.animation) { timeline in
      // seconds from the start
      let elapsed = max(0, timeline.date.timeIntervalSince(start))
      Canvas { context, size in
        // time is over - nothing to draw
        guard elapsed < lifetime else { return }
        draw(in: &context, size: size, progress: elapsed / lifetime)
      }
    }
  }
{% endhighlight %}

The most useful line here is `elapsed / lifetime`. It turns seconds into **progress** - a number from 0 (start) to 1 (end). All the math below works only with it, so if u want to make the burst 2 times slower, change `lifetime` and nothing else.

> `max(0, ...)` - the first frame can have a time that is a bit earlier than `start`, and we don't want a negative progress.

#### Make it natural

If we use the progress as is, sparks will fly with a constant speed, like robots. A real burst is fast at the beginning and slow at the end. One line can fix this:

{% highlight swift %}
let eased = 1 - pow(1 - progress, 3)
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/easing.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/easing.gif" alt="linear and eased progress" width="400"/>
</a>
</div>
<br>
<br>

Both start and finish at the same time, but look at the second one: in the middle of the time, it has already passed 87% of the way.

> How does it work? `1 - progress` is what is left: from 1 to 0. `pow(x, 3)` is `x * x * x`, and for numbers less than 1 it makes them much smaller: `0.5` becomes `0.125`. Then we flip it back: `1 - 0.125 = 0.875`. This is the same *ease out* as in usual animations, just made by hand.

#### Draw the rays

Each spark is a line that flies from the center. The end of the line is its **head**, the start is its **tail**. To place them, we need a point by an angle and a distance:

{% highlight swift %}
extension CGPoint {
  func moved(angle: Double, distance: CGFloat) -> CGPoint {
    CGPoint(x: x + cos(angle) * distance, y: y + sin(angle) * distance)
  }
}
{% endhighlight %}

> Why `cos` and `sin` - I explained with a demo in [the previous article]({% post_url 2026-12-21-draw-in-the-canvas %}), step 3.

And the drawing itself:

{% highlight swift %}
private func draw(in context: inout GraphicsContext, size: CGSize, progress: Double) {
  let eased = 1 - pow(1 - progress, 3)
  let center = CGPoint(x: size.width / 2, y: size.height / 2)
  let maxRadius = min(size.width, size.height) / 2
  // the same seed - the same "random" numbers on every frame
  var generator = SeededGenerator(seed: count)
  for index in 0..<count {
    // a small shift, so the rays are not perfectly even
    let jitter = Double.random(in: -0.15...0.15, using: &generator)
    // divide the full circle (2 * .pi) by the number of rays
    let angle = Double(index) / Double(count) * 2 * .pi + jitter
    // some rays fly farther than others
    let reach = maxRadius * CGFloat.random(in: 0.7...1, using: &generator)
    let head = reach * eased
    // the tail follows the head; max - it can't be behind the center
    let tail = max(0, head - maxRadius * 0.25)

    var ray = Path()
    ray.move(to: center.moved(angle: angle, distance: tail))
    ray.addLine(to: center.moved(angle: angle, distance: head))
    context.stroke(
      ray,
      // 1 - progress: fades out by the end
      with: .color(color.opacity(1 - progress)),
      style: StrokeStyle(lineWidth: 3 * (1 - progress) + 0.5, lineCap: .round)
    )

    // a white dot on the head
    let spark = 3 * (1 - progress)
    let point = center.moved(angle: angle, distance: head)
    context.fill(
      Path(ellipseIn: CGRect(
        x: point.x - spark,
        y: point.y - spark,
        width: spark * 2,
        height: spark * 2
      )),
      with: .color(.white.opacity(1 - progress))
    )
  }
}
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/sparks.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/sparks.gif" alt="sparks, normal speed and slow motion" width="400"/>
</a>
</div>
<br>
<br>

Remember that this function is called for **every frame**. With the usual `random`, each ray would get a new angle 60 times per second, and we would see noise. `SeededGenerator` returns the same sequence each time, so the ray #5 is always the same ray, only a bit farther.

> `SeededGenerator` is a small struct from [the previous article]({% post_url 2026-12-21-draw-in-the-canvas %}), step 7. It's also in the source code below.

### Step 4 - Confetti

The structure is the same - `TimelineView`, `Canvas`, `elapsed`. Only the movement is different: each piece falls, sways from side to side, and rotates.

{% highlight swift %}
private func draw(in context: GraphicsContext, size: CGSize, elapsed: Double) {
  var generator = SeededGenerator(seed: 7)
  for index in 0..<pieceCount {
    // "character" of the piece, the same on every frame
    let column = CGFloat.random(in: 0...size.width, using: &generator)
    let delay = Double.random(in: 0...0.6, using: &generator)
    let speed = CGFloat.random(in: 0.35...0.6, using: &generator)
    let sway = CGFloat.random(in: 10...30, using: &generator)
    let spin = Double.random(in: 2...6, using: &generator)

    // own time of the piece, it starts after its delay
    let time = max(0, elapsed - delay)
    // -20 - starts above the screen
    let fall = -20 + size.height * speed * time
    // stays at 1, and goes to 0 for the last 0.6 seconds
    let opacity = min(1, (lifetime - elapsed) / 0.6)

    // a copy, so the transform doesn't affect other pieces
    var piece = context
    piece.translateBy(x: column + sin(time * 3 + Double(index)) * sway, y: fall)
    piece.rotate(by: .radians(time * spin))
    piece.fill(
      // the center of the piece is at (0, 0), so it rotates around itself
      Path(CGRect(x: -4, y: -2.5, width: 8, height: 5)),
      // % - when colors are over, start from the first one
      with: .color(colors[index % colors.count].opacity(opacity))
    )
  }
}
{% endhighlight %}

It's hard to follow 60 pieces, so here is one of them separately:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/confetti.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/confetti.gif" alt="one piece and 60 pieces" width="400"/>
</a>
</div>
<br>
<br>

- **fall** - time multiplied by speed. The speed is a part of the height, so confetti needs the same time on a small and on a big screen
- **sway** - `sin` returns a wave from -1 to 1, we multiply it by the width of the wave. `+ Double(index)` shifts the wave, otherwise all pieces go left and right together, like soldiers
- **spin** - just an angle that grows with time

What I like here: **we store nothing**. No array of pieces, no positions, no "update" step. There is only a formula: give me the time - I'll tell u where everything is.

> In UIKit world there is `CAEmitterLayer` for such things, I used it [here]({% post_url 2021-10-10-real-world-animation %}). It's powerful and the system does all the work, but u can't control each particle. And more about translate and rotate - in [2D transformation in iOS]({% post_url 2020-12-08-affineTransformation %}).

### Step 5 - Put it all together

We have all the parts, now combine them. First, the center of the card:

{% highlight swift %}
private var emblem: some View {
  ZStack {
    Glow(color: badge.palette.glow)
      .scaleEffect(reduceMotion || isRevealed ? 1 : 0.4)
      .opacity(isRevealed ? 1 : 0)
    if !reduceMotion {
      SparkBurst(start: start, count: strength.sparkCount, color: badge.palette.glow)
        .frame(width: 260, height: 260)
        .allowsHitTesting(false)
    }
    BadgeView(badge: badge, size: 140)
      .scaleEffect(reduceMotion || isRevealed ? 1 : 0.3)
      .rotationEffect(reduceMotion || isRevealed ? .zero : .degrees(-12))
  }
  .frame(width: 220, height: 200)
}
{% endhighlight %}

> `reduceMotion` and `strength` are described in the next steps, for now just ignore them.

The sparks are 260 pt, but the frame of the whole `ZStack` is smaller. It's not a mistake: SwiftUI doesn't cut content by its frame, so sparks fly out of it, and the text below stays close to the badge.

Then add texts, a background, and place it above the dim:

{% highlight swift %}
var body: some View {
  ZStack {
    Color.black.opacity(0.45)
      .ignoresSafeArea()
    if !reduceMotion, strength.hasConfetti {
      ConfettiLayer(start: start, colors: confettiColors)
        .ignoresSafeArea()
        // confetti is only a picture, taps go through it
        .allowsHitTesting(false)
    }
    card
  }
  // makes the whole area tappable
  .contentShape(Rectangle())
  .onTapGesture {
    if Date.now.timeIntervalSince(start) >= CelebrationStrength.minimumVisible {
      dismiss()
    }
  }
  .onAppear {
    // time zero for sparks and confetti
    start = .now
    withAnimation(reduceMotion ? .easeIn(duration: 0.3) : .spring(response: 0.5, dampingFraction: 0.6)) {
      isRevealed = true
    }
    // a short vibration, works only on a real device
    UINotificationFeedbackGenerator().notificationOccurred(.success)
    AccessibilityNotification.Announcement(accessibilityText).post()
  }
  .task {
    // A card closed by a tap cancels this, and dismissing again would skip the next card.
    guard (try? await Task.sleep(for: strength.duration)) != nil else { return }
    dismiss()
  }
}
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/routine.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/routine.gif" alt="the whole card" width="240"/>
</a>
</div>
<br>
<br>

A few moments that are not obvious:

- `onAppear` is a place where both ways of animation meet: `start` begins the animation by time, `isRevealed` - by state. That's why they are in sync.
- `minimumVisible` is 2 seconds. The card appears when the user is doing something, so an accidental tap is very possible. Without this check, it would close the card before anyone has seen it.
- `.task` starts together with the view, and it's **cancelled** when the view disappears. So we don't need to stop the timer manually.

### Step 6 - Routine or rare

Should every achievement have confetti? I think no. The first cup of coffee is nice, but it's not the same as a whole year of reading. If everything is loud, nothing is special.

So there are 2 levels:

{% highlight swift %}
enum CelebrationStrength {
  case routine
  case rare

  init(_ badge: Badge) {
    self = badge.isRare ? .rare : .routine
  }

  // Taps are ignored until then, so that a stray touch can't skip the moment.
  static let minimumVisible: Double = 2

  var duration: Duration {
    self == .rare ? .seconds(5) : .seconds(4)
  }

  var sparkCount: Int {
    self == .rare ? 28 : 12
  }

  var hasConfetti: Bool {
    self == .rare
  }
}
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/routine.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/routine.gif" alt="routine achievement" width="220" style="padding:10px"/>
</a>
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/rare.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/rare.gif" alt="rare achievement" width="220" style="padding:10px"/>
</a>
</div>
<br>
<br>

All the numbers that make the celebration "louder" are in one place. If tomorrow I want a third level, I'll add one more `case` here, and the views will not change.

### Step 7 - Not everyone likes motion

For some people, movement on the screen causes dizziness or even nausea. iOS has a setting for them: **Settings -> Accessibility -> Motion -> Reduce Motion**. The system doesn't turn off our animations automatically, we have to check [`accessibilityReduceMotion`](https://developer.apple.com/documentation/swiftui/environmentvalues/accessibilityreducemotion):

{% highlight swift %}
@Environment(\.accessibilityReduceMotion) private var reduceMotion
{% endhighlight %}

What to do with it? Not just "remove everything" - the achievement is still a nice moment. We keep the card, the glow and the badge, but they only fade in:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/reduce_motion.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/reduce_motion.gif" alt="with Reduce Motion" width="220"/>
</a>
</div>
<br>
<br>

- sparks and confetti are not created at all
- the badge has its final size and angle from the beginning (`reduceMotion || isRevealed ? 1 : 0.3`)
- instead of the spring - a simple `easeIn`

And one more thing. The card appears by itself, so a person who uses VoiceOver may not know about it. This line reads the text aloud:

{% highlight swift %}
AccessibilityNotification.Announcement(accessibilityText).post()
{% endhighlight %}

## In a real app

The animation is ready, but the app adds a few more questions.

### 2 achievements at once

One cup of coffee can unlock 2 badges. We can't show both cards at the same time, so we need a queue:

{% highlight swift %}
struct CelebrationOverlay: View {
  @Binding var queue: [Badge]

  var body: some View {
    ZStack {
      // always show the first one
      if let badge = queue.first {
        UnlockCard(badge: badge) {
          withAnimation(.easeOut(duration: 0.25)) {
            queue.removeAll { $0.id == badge.id }
          }
        }
        .id(badge.id)
        .transition(.opacity)
      }
    }
  }
}
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/queue.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-achievement-animation/queue.gif" alt="2 achievements one by one" width="220"/>
</a>
</div>
<br>
<br>

The most important line is `.id(badge.id)`. Without it, SwiftUI sees the same `UnlockCard` in the same place, only with another badge. So it **reuses** the view: `isRevealed` is already `true`, `onAppear` isn't called, and there is no animation.

A new `id` means a new view, with a fresh state, and everything starts from zero.

> If a user updates the app and gets 20 badges for the old data, nobody wants to see 20 cards. In my apps, if there are more than 3 at once, they are shown as one card with a list of names.

### Play it again

It's a pity to see such a thing only once. So on the details screen, a tap on the badge plays the celebration again. I use `fullScreenCover` for this, but it slides from the bottom, and our card has its own animation. To turn off the system one:

{% highlight swift %}
// The celebration fades itself in and out, the system slide would move it as a sheet.
private func setReplaying(_ isReplaying: Bool) {
  var transaction = Transaction()
  transaction.disablesAnimations = true
  withTransaction(transaction) {
    self.isReplaying = isReplaying
  }
}
{% endhighlight %}

> [`Transaction`](https://developer.apple.com/documentation/swiftui/transaction) is a "parcel" with information about the current animation, SwiftUI passes it through all views on each update. `withAnimation` creates it for us, and here we do this manually, to say "no animation this time".

Also add `.presentationBackground(.clear)` to the content, otherwise there is a white screen instead of your app behind the card.

### Above everything

An achievement can be unlocked when a sheet is open, and an `overlay` will be **under** this sheet. In my apps, the card lives in a separate `UIWindow`, above all others. It's a topic for another article, but remember about it before testing ;].

## Pitfalls

I checked each of these in a test project, and most of them look like magic if u see them for the first time.

1. **Cancelled `sleep` doesn't stop the code.** `try? await Task.sleep(...)` just returns `nil` when the task is cancelled, and the next line is executed immediately. So after a tap the card is closed twice. If your `dismiss` means "take the next one from the queue", the next card is skipped - in my test, all the remaining cards disappeared one after another. That's why there is a `guard`, and why the queue removes a badge by its `id`.
2. **Missing `.id`.** Not only is there no animation for the second card - its `.task` isn't started again either, so the card stays on the screen until the user taps it.
3. **`TimelineView` doesn't know that u finished.** After the last spark, it still calls the code 60 times per second. For a card that lives 5 seconds it's fine, but for something permanent, remove the view or use `.animation(paused: true)`.
4. **Invisible layers catch taps.** An empty `Canvas` above a button blocks this button, even when nothing is drawn. Add `allowsHitTesting(false)` to every decoration.
5. **Random without a seed.** In an animation it's visible at once - everything is shaking.

## Conclusions

A celebration looks complex only as a whole. Divided into parts, it's one `Bool` for the badge and the glow, and 2 small formulas for sparks and confetti.

And the main idea to remember: a few elements - animate the state, a lot of elements - calculate them from time.

[download full source]({% link assets/posts/images/2026-12-22-achievement-animation/source/AchievementDemo.zip %})

## Related articles

* [Achievement unlocked - now in Flutter]({% post_url 2026-12-23-achievement-animation-in-flutter %}) - the next part, the same idea on one timeline
* [Draw in the canvas - do we really need this?]({% post_url 2026-12-21-draw-in-the-canvas %}) - how the badges are made, start here
* [Coffee that spills - liquid animation in SwiftUI]({% post_url 2026-12-22-liquid-animation %}) - the third way to animate, by simulation
* [Introduction into SwiftUI animations]({% post_url 2020-12-23-swiftUI-animation %}) - implicit and explicit animations, transitions
* [100 + 1]({% post_url 2021-10-10-real-world-animation %}) - particles with `CAEmitterLayer`
* [Onboarding animation]({% post_url 2021-10-24-onboarding-animation %}) - page indicator with progress
* [Animated background]({% post_url 2021-11-06-animated-background %}) - gradient and movement along a path
* [Animating gif]({% post_url 2021-06-20-animating-gif %}) - when the animation is already prepared
* [2D transformation in iOS]({% post_url 2020-12-08-affineTransformation %}) - math behind translate, rotate and scale
* [My first android animation]({% post_url 2022-04-01-my-first-android-animation %}) - particles on Android
* [Battery indicator in flutter]({% post_url 2024-05-04-Battery-indicator-in-flutter %}) - drawing and animation in Flutter

## Resources

* [TimelineView](https://developer.apple.com/documentation/swiftui/timelineview)
* [Canvas](https://developer.apple.com/documentation/swiftui/canvas)
* [withAnimation](https://developer.apple.com/documentation/swiftui/withanimation(_:_:))
* [Transaction](https://developer.apple.com/documentation/swiftui/transaction)
* [accessibilityReduceMotion](https://developer.apple.com/documentation/swiftui/environmentvalues/accessibilityreducemotion)
* [Motion, Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/motion)
