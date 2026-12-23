---
layout: post
comments: true
title: "Pour me a coffee - waves and stream in SwiftUI"
categories: article
tags: [iOS, swift, SwiftUI, animation, SpriteKit, Canvas]
excerpt_separator: <!--more-->
comments_id: 132

author:
- kyryl horbushko
- another world
- 🇺🇦 Ukraine 🇺🇦
---

In [the article about liquid]({% post_url 2026-12-22-liquid-animation %}) we made coffee that moves together with the phone. But put the phone on a table, and in a second the coffee looks frozen. And one more thing: in [Coffee Mania]({% post_url 2023-12-01-coffee-mania %}) u tap a drink to log it, and nothing happens with the drink itself. So now the coffee is always a bit alive, and on a tap it's poured.
<!--more-->

This is how it looks:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/pour.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/pour.gif" alt="coffee is poured from one mug into another" width="360"/>
</a>
</div>
<br>
<br>

The plan:

1. **What we build**
2. **Which way to animate?**
3. **Waves and pour, step by step**
4. **In a real app**
5. **Pitfalls**

## What we build

We continue with the mug from the previous article. It already has a surface that can tilt, a spring, and ripples. If these words say nothing to u, read [that article]({% post_url 2026-12-22-liquid-animation %}) first, it's the base for everything here.

New parts:

- **waves** - move all the time, even when the phone doesn't
- **source** - the upper mug, it leans and becomes empty
- **stream** - the coffee in the air
- **target** - the lower mug, it becomes full
- **splash** - a few drops when the stream lands

> In the app, the target is not a mug but a card with the caffeine level. The idea is the same, and with 2 mugs it's easier to see what happens.

## Which way to animate?

Previously we found 3 ways to animate: by state, by time and by simulation. The first question for each new part is "which one?". Here we need all of them:

| Part | Way | Why |
|---|---|---|
| Lean of the mug | by state | goes from A to B, SwiftUI does it for us |
| Waves, stream, splash | by time | everything is known in advance |
| Level of the coffee | by simulation | the target can change in the middle of the way |

In the previous article I said that liquid needs a simulation. So why is the stream "by time"? Because nobody can touch it. It lives for less than a second, always flies the same way, and doesn't care about the tilt of the phone. If there is a formula - use the formula, it's simpler.

## Waves and pour, step by step

> As before, I added comments to the snippets. The real files have far fewer of them.

### Step 1 - Travelling wave

We already have ripples, but each one is a spring that wants to return to 0. Without a push they die out in a second. This is correct, but boring. So we need something that never stops:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/wave.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/wave.gif" alt="without and with a travelling wave" width="400"/>
</a>
</div>
<br>
<br>

And the best candidate is `sin`: it goes up and down forever.

{% highlight swift %}
struct LiquidWave {
  static let none = LiquidWave(height: 0)

  var time: CGFloat = 0
  var phase: CGFloat = 0
  var height: CGFloat = 1.5

  /// `position` is -1 at the left wall and 1 at the right one.
  func lift(at position: CGFloat, isBack: Bool = false) -> CGFloat {
    // the back wave goes the other way (step 2)
    let direction: CGFloat = isBack ? -1 : 1
    let shift: CGFloat = isBack ? 2 : 0
    return sin(position * 4 + direction * time * 1.8 + phase + shift) * height
  }
}
{% endhighlight %}

A lot of numbers in one line, so one by one:

- `position * 4` - how many waves fit into the mug. From wall to wall `position` changes by 2, so inside of `sin` it's 8. One full wave is `2 * .pi`, about 6.28, so we see a bit more than one
- `time * 1.8` - how fast the wave travels. One full wave passes in `6.28 / 1.8`, about 3.5 seconds
- `phase` - where the wave starts (step 3)
- `height` - how high it is. Our mug lives in a 100x100 space, so 1.5 is really small

> Why does it travel? With `time` inside of `sin`, each moment the whole picture shifts a bit to the side. And if u move `time` outside, like `sin(position * 4) * sin(time)`, the wave stays in place and only goes up and down. Like the ripples do.

Now add it to the lift of the surface, next to the tilt and the ripples:

{% highlight swift %}
let offset = x - Mug.midX
let position = offset / Mug.halfWidth
let lift = offset * tan(surface.angle)
  + surface.ripple(at: position)
  + wave.lift(at: position, isBack: isBack)
{% endhighlight %}

And the time comes from the scene, on each frame:

{% highlight swift %}
override func update(_ currentTime: TimeInterval) {
  // ...
  wave.time = CGFloat(currentTime)
  // ...
}
{% endhighlight %}

No `dt`, no springs, nothing to store. We ask "what is the time?" and get the picture.

### Step 2 - Back wave

One wave looks like a paper cutout. In a real mug we see 2 edges of the surface: the near one and the far one. So add one more wave behind:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/back.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/back.gif" alt="one wave and two waves" width="400"/>
</a>
</div>
<br>
<br>

It's the same function, but with `isBack: true`: the direction is opposite, and the start is shifted by 2, so the waves don't match. In the scene, it's one more node with the same color, half transparent, and under all layers:

{% highlight swift %}
backWaveNode.fillColor = layerNodes[0].fillColor.withAlphaComponent(0.5)
backWaveNode.lineWidth = 0
// layers start from 0, so -1 is behind them
backWaveNode.zPosition = -1
addChild(backWaveNode)
{% endhighlight %}

We see it only where the front wave is lower. A cheap trick, but the coffee gets some depth.

### Step 3 - Different phase

One mug is fine. But when there are a few of them, they move like soldiers:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/phase.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/phase.gif" alt="the same phase and different phases" width="400"/>
</a>
</div>
<br>
<br>

The time is the same for everyone, so the picture is the same too. `phase` moves the start of the wave:

{% highlight swift %}
MugView(drink: .coffee, wave: LiquidWave(phase: 0))
MugView(drink: .coffee, wave: LiquidWave(phase: 2))
MugView(drink: .coffee, wave: LiquidWave(phase: 4))
{% endhighlight %}

Why not `.random`? Because then the wave jumps each time when the view is created again, for example during the scroll. In the app I calculate the phase from the levels of the drink, so latte always has the phase of latte.

### Step 4 - Lean and drain

Time to pour. The mug has to lean, and this is the simplest part - animation by state:

{% highlight swift %}
withAnimation(.easeOut(duration: Constants.leanDuration)) {
  isLeaning = true
}
{% endhighlight %}

`isLeaning` is converted into an angle (28 degrees to the left) for [`rotationEffect`](https://developer.apple.com/documentation/swiftui/view/rotationeffect(_:anchor:)). The scene gets the same angle too and adds it to the tilt of the phone. For the coffee there is no difference what is tilted, the phone or the mug:

{% highlight swift %}
var tilt = tilt()
tilt.angle += lean
{% endhighlight %}

Next question: where does the stream start? At the corner of the rim, let's call it **the lip**. We know where it is while the mug stands straight. But then the mug turns, and the corner moves:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/lip.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/lip.png" alt="the corner of the rim before and after the rotation" width="300"/>
</a>
</div>
<br>
<br>

There is a formula for the rotation of a point around the center:

{% highlight swift %}
static func lip(in frame: CGRect, lean: CGFloat) -> CGPoint {
  // leaning to the left - pour from the left corner
  let side = lean < 0 ? left : right
  // from the center of the mug to the corner, in real points
  let x = (side - 50) / 100 * frame.width
  let y = (rim - 50) / 100 * frame.height
  // turn it, and go back from "from the center" to "on the screen"
  return CGPoint(
    x: frame.midX + x * cos(lean) - y * sin(lean),
    y: frame.midY + x * sin(lean) + y * cos(lean)
  )
}
{% endhighlight %}

> Where does this formula come from? See [rotation matrix](https://en.wikipedia.org/wiki/Rotation_matrix), or my article about [2D transformation]({% post_url 2020-12-08-affineTransformation %}). But u don't have to know it by heart, I don't.

And the last thing for the source - it has to become empty. `drained` is 0 for a full mug and 1 for an empty one, and the surface sinks to the bottom:

{% highlight swift %}
let sinking = (Mug.bottom - tops[index]) * drained
// 1 almost all the time, and goes to 0 for the last third
let steepness = min(max((1 - drained) * 3, 0), 1)
return max(tops[index] + surface.loss + sinking - lift * share * steepness, Mug.rim)
{% endhighlight %}

What is `steepness` for? Compare the last moments:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/drain.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/drain.gif" alt="draining with a tilted surface and with a flat one" width="400"/>
</a>
</div>
<br>
<br>

*(2 times slower than in the app)*

On the left, the surface stays tilted and wavy, so when its level is already at the bottom, some coffee is still above it. Look closely: a small puddle stays there and never leaves. On the right, the last third becomes flat, and nothing is left. Our mug has a round bottom, so the puddle is small. In a glass with a flat bottom, a whole corner stays full.

### Step 5 - Path of the stream

The stream starts at the lip and ends at the surface of the target. Between them there is a curve: the coffee first goes to the side, and then falls.

For such curves we have a [quadratic Bezier](https://en.wikipedia.org/wiki/B%C3%A9zier_curve). It needs 3 points: start, end, and a **control** point, that pulls the curve like a magnet:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/curve.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/curve.png" alt="curve with the start, end and control points" width="300"/>
</a>
</div>
<br>
<br>

The control point is right above the end, on the height of the start. So the stream leaves the mug horizontally and lands vertically:

{% highlight swift %}
var control: CGPoint {
  CGPoint(x: end.x, y: start.y)
}

/// `share` is 0 at the mug and 1 at the landing point.
func point(at share: CGFloat) -> CGPoint {
  let rest = 1 - share
  // the closer to a point, the bigger its part in the result
  return CGPoint(
    x: rest * rest * start.x + 2 * rest * share * control.x + share * share * end.x,
    y: rest * rest * start.y + 2 * rest * share * control.y + share * share * end.y
  )
}
{% endhighlight %}

> `Path` has [`addQuadCurve`](https://developer.apple.com/documentation/swiftui/path/addquadcurve(to:control:)), and it does the same. But it draws the whole curve with one width. We need separate points, and the next 2 steps show why.

### Step 6 - Falling

A stream is not the whole curve at once. It has a head (the first drop) and a tail (the last one), and both of them fall:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/stream.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/stream.gif" alt="stream from the first drop to the last one, 5 times slower" width="200"/>
</a>
</div>
<br>
<br>

*(5 times slower than in the app)*

So for any moment we need only 2 numbers - where is the tail and where is the head:

{% highlight swift %}
// how long one drop falls
static let fallDuration: CGFloat = 0.32
// how long the mug pours
static let flowDuration: CGFloat = 0.36

/// The part of the way covered by liquid, nil before the pour and after everything has landed.
func span(at time: CGFloat) -> ClosedRange<CGFloat>? {
  guard time > 0,
    time < Self.fallDuration + Self.flowDuration else {
    return nil
  }
  // the tail does the same as the head, but starts later
  return Self.fallen(for: time - Self.flowDuration)...Self.fallen(for: time)
}

private static func fallen(for time: CGFloat) -> CGFloat {
  let progress = min(max(time / fallDuration, 0), 1)
  return progress * progress
}
{% endhighlight %}

`progress * progress` is gravity. In a half of the time a drop passes only a quarter of the way, and the rest - in the second half. Everything that falls does this. Without it, the coffee moves like an elevator.

### Step 7 - Shape of the stream

Now draw it. We go from the tail to the head by 28 small segments, and each one has its own width:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/taper.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/taper.png" alt="simple line, tapered stream, stream with a highlight" width="400"/>
</a>
</div>
<br>
<br>

{% highlight swift %}
private func width(from: CGFloat, to: CGFloat) -> CGFloat {
  // when did this piece leave the mug: 0 - the first, 1 - the last
  let departure = stream.departure(at: (from + to) / 2, time: time)
  // thin at both ends, normal in the middle
  let taper = min(1, 0.35 + min(departure, 1 - departure) * 5)
  // Falling liquid speeds up, and the stream becomes thinner.
  return Constants.width * taper * (1 - 0.4 * to)
}
{% endhighlight %}

The last line is easy to check: open a tap a little, and look at the water. At the bottom the stream is thinner than at the top. The same amount of water moves faster, so it needs less space.

`departure` is `fallen` in the opposite direction. There we had the time and asked for the place, here we have the place and ask for the time. The opposite of a square is a square root:

{% highlight swift %}
func departure(at share: CGFloat, time: CGFloat) -> CGFloat {
  // how long it takes to fall to this place
  let fallTime = Self.fallDuration * share.squareRoot()
  return min(max((time - fallTime) / Self.flowDuration, 0), 1)
}
{% endhighlight %}

And draw each segment with round ends, so there are no gaps between them:

{% highlight swift %}
context.stroke(
  segment,
  with: .color(color),
  style: StrokeStyle(lineWidth: width, lineCap: .round)
)
// the same line, moved a bit to the light
highlight.addPath(segment.offsetBy(dx: -width * 0.2, dy: -width * 0.2))
{% endhighlight %}

`highlight` is drawn at the end as a thin half transparent white line. It costs nothing, but the stream becomes round.

All this lives in a [`Canvas`](https://developer.apple.com/documentation/swiftui/canvas) inside of a [`TimelineView`](https://developer.apple.com/documentation/swiftui/timelineview), the same pair as for [the confetti]({% post_url 2026-12-22-achievement-animation %}):

{% highlight swift %}
TimelineView(.animation) { timeline in
  StreamCanvas(
    stream: stream,
    color: color,
    // seconds from the first drop
    time: CGFloat(timeline.date.timeIntervalSince(startDate)) * speed,
    hasSplash: hasSplash
  )
}
{% endhighlight %}

### Step 8 - Landing

When the first drop lands, 3 things happen at the same moment: the level goes up, the surface gets a hit, and small drops jump out:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/splash.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/splash.gif" alt="only the level and the level with a splash" width="400"/>
</a>
</div>
<br>
<br>

**The level.** It's the same `drained`, only now it goes down. And it's our old friend `Spring`:

{% highlight swift %}
private var drained = Spring(frequency: 7, damping: 0.8)
{% endhighlight %}

With `damping` of 0.8 there is almost no bounce, the level just moves softly. Why a spring and not `withAnimation`? The user can pour one more coffee while the level still moves. A spring doesn't care, it gets a new target and continues with the current speed.

**The hit.** The ripples from the previous article finally get a job. We push their springs, and they calm down on their own:

{% highlight swift %}
/// Makes waves, as if something fell into the liquid.
mutating func disturb(_ strength: CGFloat) {
  ripples[0].velocity += strength
  // the same trick as before, so the waves are not the same
  ripples[1].velocity -= strength * 0.7
}
{% endhighlight %}

**The drops.** In the previous article, each drop stored its position and speed, because the gravity depended on the hand of the user. These ones live for 0.4 seconds, so nobody will notice if they ignore the tilt. And without the tilt, there is a formula:

{% highlight swift %}
// each next drop starts a bit later
let age = time - CGFloat(index) * 0.045
// even ones to the right, odd ones to the left
let side: CGFloat = index.isMultiple(of: 2) ? 1 : -1
let speed = 25 + CGFloat(index * 37 % 40)
let rise = 85 + CGFloat(index * 53 % 45)
let center = CGPoint(
  x: stream.end.x + side * speed * age,
  // up with the speed `rise`, and gravity returns it back
  y: stream.end.y - rise * age + 260 * age * age
)
{% endhighlight %}

> What is `index * 37 % 40`? A random number for the poor. `Canvas` draws the same drop many times, and with the real `.random` it would jump on each frame. This one looks random, but for the same `index` it's always the same.

Now put everything in the right order:

{% highlight swift %}
// 1. lean the mug
withAnimation(.easeOut(duration: Constants.leanDuration)) {
  isLeaning = true
}
try? await Task.sleep(for: .seconds(Constants.leanDuration))

// 2. the first drop leaves
pour = Pour(stream: stream, startDate: .now)
isDrained = true
try? await Task.sleep(for: .seconds(PourStream.fallDuration))

// 3. and lands
level += 1 / 3
splash += 1
try? await Task.sleep(for: .seconds(PourStream.flowDuration))

// 4. return the mug, it refills on the way back
withAnimation(.spring(duration: 0.4, bounce: 0.35)) {
  isLeaning = false
}
isDrained = false
try? await Task.sleep(for: .seconds(PourStream.splashDuration))

// 5. remove the stream
pour = nil
{% endhighlight %}

It reads like a script for a movie, and this is why I like `async` for such things. With delays inside of closures, it would be a pyramid.

> `splash` is just a counter. The view tells the scene "something fell" each time when the number changes. With a `Bool`, we would have to return it back to `false`.

### Step 9 - Reduce Motion

If the user [asked for less motion](https://developer.apple.com/documentation/swiftui/environmentvalues/accessibilityreducemotion), there are no waves and no pour. Only the result:

{% highlight swift %}
guard !reduceMotion else {
  level += 1 / 3
  return
}
{% endhighlight %}

`StillLiquidView` from the previous article also learned about `drained`, so it shows the new level at once. The coffee is logged, and nobody is dizzy.

## In a real app

**Data is faster than coffee.** On a tap, the app saves the drink, and the new caffeine value comes back in a moment. The stream is still in the air, but the card already shows the new number. It looks like a bug. So the app remembers the old value when the pour starts, and shows it until the drink lands.

**A few pours at once.** Some people tap faster than the coffee falls. In the demo I ignore such taps, but in the app each pour has its own `id` and lives in an array. The card goes back to the real value only when the last one has landed.

**Battery.** Previously, when the phone was on a table, the scene didn't create new paths, because the surface didn't move. Now it moves always. So I did 2 things:

- the waves are slow, so while nothing else moves, about every second frame is enough
- in Low Power Mode there are no waves at all

{% highlight swift %}
guard !ProcessInfo.processInfo.isLowPowerModeEnabled else {
  return .none
}
{% endhighlight %}

See [`isLowPowerModeEnabled`](https://developer.apple.com/documentation/foundation/processinfo/islowpowermodeenabled). If the user asks to save energy, waves in a picture of coffee are the first thing to turn off.

**Tests.** `PourStream` is only numbers, so we can check the whole flight without a screen:

{% highlight swift %}
func testStreamLandsWhenTheFallEndsAndDisappearsAfterTheLastDrop() throws {
  XCTAssertNil(stream.span(at: 0))
  let landing = try XCTUnwrap(stream.span(at: PourStream.fallDuration))
  XCTAssertEqual(landing.lowerBound, 0)
  XCTAssertEqual(landing.upperBound, 1)
  XCTAssertNil(stream.span(at: PourStream.fallDuration + PourStream.flowDuration))
}
{% endhighlight %}

## Pitfalls

1. **Frame of a turned mug.** To know where the lip is, we need the frame of the mug. If u read it inside of the rotated view, u get the box around the turned picture, and it's bigger. Read it outside of `rotationEffect`, or before the lean starts.
2. **Different coordinates.** The start is taken from one view, the end from another, and the stream is drawn in a third one. All of them must speak the same language, so give the parent a name with [`coordinateSpace`](https://developer.apple.com/documentation/swiftui/view/coordinatespace(_:)), and ask for all frames in it.
3. **Waves without water.** When there is only a bit of coffee, a wave can go below the bottom and show it. `steepness` from step 4 saves us here too: less coffee - smaller waves.
4. **Milk on white, coffee on black.** The stream flies outside of the mug, so the background can be any. A shadow helps milk, and the highlight helps coffee.
5. **Free coffee.** In the previous article I was proud that the ripples keep the amount of coffee the same. This wave doesn't: the level goes up and down by 0.3 points, while the depth is 36. I checked it, and nobody will see it. But if u make `height` much bigger, u will.

The contrast (pitfall 4), without help and with it:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/contrast.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-27-liquid-waves-and-pour/contrast.png" alt="milk on white and coffee on black, without and with a shadow and a highlight" width="400"/>
</a>
</div>
<br>
<br>

## Conclusions

A wave is one `sin`, a stream is one curve and 2 numbers, and a splash is 7 circles. The hardest part was not to draw them, but to make everything happen at the right moment.

And don't look for one best way to animate. In this small effect the mug moves by state, the stream by time, and the level by simulation. Each part takes what is simpler for it.

Now the only thing the app can't do is to make a real coffee. I'm working on it ;].

[download full source]({% link assets/posts/images/2026-12-27-liquid-waves-and-pour/source/PourDemo.zip %})

## Related articles

* [Coffee that spills - liquid animation in SwiftUI]({% post_url 2026-12-22-liquid-animation %}) - the first part: tilt, spring, ripples and drops
* [Achievement unlocked - celebration animation in SwiftUI]({% post_url 2026-12-22-achievement-animation %}) - animation by state and by time
* [Draw in the canvas - do we really need this?]({% post_url 2026-12-21-draw-in-the-canvas %}) - paths, curves and drawing with code
* [Introduction into SwiftUI animations]({% post_url 2020-12-23-swiftUI-animation %}) - implicit and explicit animations, transitions
* [2D transformation in iOS]({% post_url 2020-12-08-affineTransformation %}) - math behind translate, rotate and scale
* [Coffee Mania]({% post_url 2023-12-01-coffee-mania %}) - the app where this coffee lives

## Resources

* [Bézier curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve)
* [Rotation matrix](https://en.wikipedia.org/wiki/Rotation_matrix)
* [Sine, Cosine, Tangent](https://www.mathsisfun.com/sine-cosine-tangent.html)
* [Canvas](https://developer.apple.com/documentation/swiftui/canvas)
* [TimelineView](https://developer.apple.com/documentation/swiftui/timelineview)
* [SKScene](https://developer.apple.com/documentation/spritekit/skscene)
* [Motion, Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/motion)
