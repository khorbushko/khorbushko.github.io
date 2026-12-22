---
layout: post
comments: true
title: "Achievement unlocked - now in Flutter"
categories: article
tags: [flutter, dart, animation, CustomPainter, UI, tutorial]
excerpt_separator: <!--more-->
comments_id: 129

author:
- kyryl horbushko
- another world
- 🇺🇦 Ukraine 🇺🇦
---

In the [previous article]({% post_url 2026-12-22-achievement-animation %}) we celebrated achievements in SwiftUI. Then a training app I work on needed the same, and this app is written in Flutter. So let's do it again, but in a Flutter way.
<!--more-->

This is how it looks:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/unlocked.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/unlocked.gif" alt="achievement unlocked" width="360"/>
</a>
</div>
<br>
<br>

Again, no images, no video, no packages - only what Flutter has inside.

But why is it a banner and not a big card on the full screen? In this app, an achievement can be unlocked in the middle of a game. A full-screen card would stop the user, and nobody likes to lose because of a "Congratulations!" ;]. The banner says the same, but it doesn't disturb.

The plan:

1. **What we build**
2. **One timeline**
3. **Animation, step by step**
4. **In a real app**
5. **Pitfalls**

## What we build

As usual, divide it into simple parts:

- **banner** - slides from the top, waits, and goes back
- **badge** - pops up with a small bounce
- **burst** - a glow and sparks behind the badge
- **sheen** - a strip of light that runs across the badge

If u have read the previous part, most of the tools have a pair here:

| SwiftUI | Flutter |
|---|---|
| `Canvas` | [`CustomPainter`](https://api.flutter.dev/flutter/rendering/CustomPainter-class.html) |
| `withAnimation` | [`AnimationController`](https://api.flutter.dev/flutter/animation/AnimationController-class.html) and [`Curve`](https://api.flutter.dev/flutter/animation/Curve-class.html) |
| `TimelineView` | [`AnimatedBuilder`](https://api.flutter.dev/flutter/widgets/AnimatedBuilder-class.html) |

> It's not an exact match, only a hint about where to look.

## One timeline

In SwiftUI, I used 2 ways to animate: by state for the badge, and by time for the sparks. Here I use only one.

There is a single number that goes from 0 to 1 in 3.2 seconds. And each part of the animation takes only its own **slice** of this way:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/timeline.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/timeline.gif" alt="each part has its own slice of the timeline" width="440"/>
</a>
</div>
<br>
<br>

The black line is our number. When it enters a slice, this part starts to move. When it leaves - the part is done.

What I like here: the whole scenario is in one place. No delays, no "start this when that is finished". If u want to make everything slower, change one duration, and all parts stay in sync.

## Animation, step by step

> I added comments to the snippets, so u can see what each line does. The real files have far fewer of them.

### Step 1 - Draw the badge

[`CustomPainter`](https://api.flutter.dev/flutter/rendering/CustomPainter-class.html) gives us a `canvas` and a `size`, and we draw whatever we want:

{% highlight dart %}
@override
void paint(Canvas canvas, Size size) {
  final center = size.center(Offset.zero);
  final radius = size.shortestSide / 2;
  // the inner circle, a bit smaller than the badge
  final face = Rect.fromCircle(center: center, radius: radius * 0.76);

  // the order matters: each next one is drawn above the previous
  _drawRim(canvas, center, radius);
  _drawFace(canvas, face);
  _drawGloss(canvas, face);
  _drawSheen(canvas, face);
}
{% endhighlight %}

The most interesting part is the rim with teeth. We go around the circle, and every second point is a bit closer to the center:

{% highlight dart %}
void _drawRim(Canvas canvas, Offset center, double radius) {
  final rim = Path();
  // 2 points for each tooth: the top and the gap
  for (var i = 0; i < _teeth * 2; i++) {
    final angle = i * math.pi / _teeth;
    final distance = i.isEven ? radius : radius * 0.9;
    // a point by an angle and a distance
    final point = center + Offset.fromDirection(angle, distance);
    if (i == 0) {
      rim.moveTo(point.dx, point.dy);
    } else {
      rim.lineTo(point.dx, point.dy);
    }
  }
  rim.close();
{% endhighlight %}

> In Swift, we wrote `cos` and `sin` for this. [`Offset.fromDirection`](https://api.flutter.dev/flutter/dart-ui/Offset/Offset.fromDirection.html) does the same job, so no math here. If u want to know what is inside - see step 3 in [Draw in the canvas]({% post_url 2026-12-21-draw-in-the-canvas %}).

Then a gradient from a light color to a dark one. These 2 colors are the only difference between the levels:

{% highlight dart %}
enum AchievementTier {
  bronze(Color(0xFFE6A06A), Color(0xFF9A5527)),
  silver(Color(0xFFE9EEF3), Color(0xFF8C99A6)),
  gold(Color(0xFFFFE07A), Color(0xFFC98A12)),
  platinum(Color(0xFFB9F1FF), Color(0xFF5A6FD6));

  const AchievementTier(this.light, this.dark);

  final Color light;
  final Color dark;
}
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/badges.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/badges.png" alt="bronze, silver, gold and platinum badges" width="400"/>
</a>
</div>
<br>
<br>

The icon in the center is a usual [`Icon`](https://api.flutter.dev/flutter/widgets/Icon-class.html), placed above the painter. No need to draw what already exists.

The last thing in every painter:

{% highlight dart %}
@override
bool shouldRepaint(MedallionPainter old) {
  return old.light != light || old.dark != dark || old.sheen != sheen;
}
{% endhighlight %}

When the widget is built again, Flutter asks: "do I need to draw this again?". We compare everything that affects the picture. If u forget one property, the animation of this property will be frozen.

### Step 2 - Start the clock

[`AnimationController`](https://api.flutter.dev/flutter/animation/AnimationController-class.html) is the number that goes from 0 to 1:

{% highlight dart %}
_controller = AnimationController(
  vsync: this,
  duration: UnlockTimeline.duration,
  // Otherwise the banner lives 160 ms when animations are disabled.
  animationBehavior: AnimationBehavior.preserve,
);
{% endhighlight %}

- `duration` - 3.2 seconds
- `vsync` - who tells the controller that it's time for the next frame. `this` works because our state is declared `with SingleTickerProviderStateMixin`
- `animationBehavior` - about this one in step 7

> A **ticker** is a small object that calls u on every frame of the screen. `vsync` also means that the ticker is muted when its part of the screen isn't visible, so there is no useless work.

The controller lives longer than one `build`, so we create it in `initState` and must release it in `dispose`:

{% highlight dart %}
@override
void dispose() {
  unawaited(_subscription.cancel());
  _controller.dispose();
  super.dispose();
}
{% endhighlight %}

To run the animation from the beginning - `_controller.forward(from: 0)`.

### Step 3 - Slide in and out

Now we cut the first slice, with [`Interval`](https://api.flutter.dev/flutter/animation/Interval-class.html):

{% highlight dart %}
: enter = CurvedAnimation(
    parent: parent,
    curve: const Interval(0, 0.14, curve: Curves.easeOutBack),
  ),
{% endhighlight %}

It means: while the controller goes from 0 to 0.14, `enter` goes the **whole** way from 0 to 1. After this it stays at 1. So `enter` doesn't know about other parts, it has its own small life.

The curve says how to move inside of the slice. Compare:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/slide.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/slide.gif" alt="easeOut and easeOutBack" width="440"/>
</a>
</div>
<br>
<br>

`easeOutBack` goes a bit further than needed and returns back - the same idea as `spring` in SwiftUI. All curves are drawn in [the docs](https://api.flutter.dev/flutter/animation/Curves-class.html), just pick one.

`exit` is the same, but with the slice from 0.86 to 1. And now both of them move the banner:

{% highlight dart %}
return AnimatedBuilder(
  // calls the builder on each change of the animation
  animation: widget.animation,
  child: _card(),
  builder: (context, child) {
    final enter = _timeline.enter.value;
    final exit = _timeline.exit.value;
    // start: -120, in the middle: 0, end: -120
    final dy = widget.reduceMotion ? 0.0 : (enter - 1 - exit) * 120;
    return Opacity(
      opacity: enter.clamp(0.0, 1.0) * (1 - exit),
      child: Transform.translate(offset: Offset(0, dy), child: child),
    );
  },
);
{% endhighlight %}

2 moments here:

- **`clamp`**. `easeOutBack` goes above 1, that's how we get the bounce. For a position it's fine, but there is no opacity 1.1, and Flutter stops with an error in a debug build. `clamp` keeps the value between 0 and 1.
- **`child`**. The builder is called for every frame, but the card inside doesn't change. So we create it once, give it to `AnimatedBuilder`, and get the same one back in the builder. Flutter moves it, but doesn't build it again.

> `reduceMotion` is described in step 7, for now just ignore it.

### Step 4 - Pop

The badge should appear, become bigger than needed, and calm down. This is 2 different movements, and one curve is not enough. For such cases, there is [`TweenSequence`](https://api.flutter.dev/flutter/animation/TweenSequence-class.html):

{% highlight dart %}
static final _popSequence = TweenSequence<double>([
  // wait for the banner
  TweenSequenceItem(tween: ConstantTween(0), weight: 8),
  // grow, more than needed
  TweenSequenceItem(
    tween: Tween<double>(
      begin: 0,
      end: 1.25,
    ).chain(CurveTween(curve: Curves.easeOut)),
    weight: 10,
  ),
  // return to the normal size, like on a spring
  TweenSequenceItem(
    tween: Tween<double>(
      begin: 1.25,
      end: 1,
    ).chain(CurveTween(curve: Curves.elasticOut)),
    weight: 22,
  ),
  // do nothing until the end
  TweenSequenceItem(tween: ConstantTween(1), weight: 60),
]);
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/pop.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/pop.gif" alt="one curve and a sequence" width="440"/>
</a>
</div>
<br>
<br>

A [`Tween`](https://api.flutter.dev/flutter/animation/Tween-class.html) is just a pair: from and to. And `weight` is a part of the time, **not** seconds. Here all weights give 100 in total, so it's easy to read them as percents: 8% wait, 10% grow, 22% calm down, 60% do nothing.

> `1.25` and all the weights are not calculated from anything. Change them and play ;].

### Step 5 - Burst

One more slice - from 0.12 to 0.5. It starts when the badge starts to grow, so it looks like the badge pushes the sparks out:

{% highlight dart %}
@override
void paint(Canvas canvas, Size size) {
  // out of the slice - nothing to draw
  if (progress <= 0 || progress >= 1) {
    return;
  }
  final center = size.center(Offset.zero);
  // 1 at the start, 0 at the end
  final fade = 1 - progress;

// ...

  final spark = Paint()..color = color.withValues(alpha: fade);
  for (var i = 0; i < _sparks; i++) {
    // every second spark is bigger and flies farther
    final isBig = i.isEven;
    // divide the full circle (2 * pi) by the number of sparks
    final angle = i * 2 * math.pi / _sparks;
    final reach = isBig ? 0.75 : 0.55;
    final distance = size.width * (0.3 + progress * reach);
    canvas.drawCircle(
      center + Offset.fromDirection(angle, distance),
      (isBig ? 2.6 : 1.8) * fade + 0.4,
      spark,
    );
  }
}
{% endhighlight %}

> `// ...` is the glow - a circle with a gradient from a color to nothing. It's in the source code below.

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/burst.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/burst.gif" alt="burst, normal speed and slow motion" width="440"/>
</a>
</div>
<br>
<br>

As with the confetti, we store nothing: give me the progress - I'll draw the picture for it.

In SwiftUI, I used random with a seed, to make the sparks less perfect. Here the badge is small, and 2 kinds of sparks are enough. No random - no seed - no problems with it.

> We draw outside of the `size`, and it's fine: `CustomPaint` doesn't cut the picture. But the banner does (`clipBehavior: Clip.antiAlias`), so sparks never fly out of it.

### Step 6 - Sheen

A strip of light, that makes the badge look like metal. It's a rotated rectangle with a gradient: transparent - white - transparent.

{% highlight dart %}
// from the left side of the badge to the right one
final x = (progress * 2 - 1) * face.width;

// ...

canvas.translate(face.center.dx + x, face.center.dy);
canvas.rotate(math.pi / 5);
canvas.drawRect(strip, Paint()..shader = gradient.createShader(strip));
{% endhighlight %}

But the badge is round and the strip isn't:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/sheen.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/sheen.gif" alt="sheen without and with a clip" width="440"/>
</a>
</div>
<br>
<br>

So before drawing we say: everything outside of this circle should be cut.

{% highlight dart %}
// remember the canvas as it is
canvas.save();
canvas.clipPath(Path()..addOval(face));
drawSheenStrip(canvas, face, sheen);
// and return it back
canvas.restore();
{% endhighlight %}

> `clipPath`, `translate` and `rotate` change the canvas for **everything** that is drawn after them. In SwiftUI we made a copy of the context for this, here we have a pair of [`save`](https://api.flutter.dev/flutter/dart-ui/Canvas/save.html) and [`restore`](https://api.flutter.dev/flutter/dart-ui/Canvas/restore.html).

All the parts are ready, put them together:

{% highlight dart %}
return AnimatedBuilder(
  animation: widget.animation,
  builder: (context, _) {
    return CustomPaint(
      // painter draws behind the child
      painter: BurstPainter(
        progress: _timeline.burst.value,
        color: achievement.tier.light,
      ),
      child: Transform.scale(
        scale: _timeline.pop.value,
        child: AchievementBadge(
          achievement: achievement,
          sheen: _timeline.sheen.value,
        ),
      ),
    );
  },
);
{% endhighlight %}

One controller, and each part takes its own value from it.

### Step 7 - Not everyone likes motion

I wrote about this in the previous part: some people feel bad because of movement on the screen, and both systems have a setting for them. And here I had a surprise.

The first thing u find in Flutter is [`MediaQuery.disableAnimationsOf`](https://api.flutter.dev/flutter/widgets/MediaQuery/disableAnimationsOf.html). I used it, and was sure that everything is fine. But on iOS, **Reduce Motion** has its own flag - [`reduceMotion`](https://api.flutter.dev/flutter/dart-ui/AccessibilityFeatures/reduceMotion.html), and `MediaQuery` knows nothing about it. So on iPhone, my check never worked.

We need both:

{% highlight dart %}
bool shouldReduceMotion(BuildContext context) {
  final features = View.of(context).platformDispatcher.accessibilityFeatures;
  // Android sets the first one, iOS - the second one.
  return MediaQuery.disableAnimationsOf(context) || features.reduceMotion;
}
{% endhighlight %}

And one more surprise, now with the first flag. When it's on, Flutter tries to help and plays controllers 20 times faster. For a button, it's fine. But our controller also decides how long the banner is **visible**, and 3.2 seconds become 0.16. The user sees a blink instead of an achievement.

That's why there is `AnimationBehavior.preserve` in step 2: don't touch the duration, I'll handle this on my own.

The result - the banner only fades in and out, the badge just stays there, and there is still time to read the text:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/reduce_motion.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/reduce_motion.gif" alt="with Reduce Motion" width="360"/>
</a>
</div>
<br>
<br>

And don't forget about people who don't see the banner at all. It appears by itself, so VoiceOver and TalkBack should read it. For this, the card is wrapped into [`Semantics`](https://api.flutter.dev/flutter/widgets/Semantics-class.html):

{% highlight dart %}
return Semantics(
  // read it when it appears
  liveRegion: true,
  container: true,
{% endhighlight %}

## In a real app

### 2 achievements at once

One training can unlock several badges, so we need a queue. The controller already knows when the banner is finished, we only have to listen:

{% highlight dart %}
_controller.addStatusListener((status) {
  if (status.isCompleted) {
    _showNext();
  }
});
{% endhighlight %}

{% highlight dart %}
void _showNext() {
  setState(() {
    _current = _queue.isEmpty ? null : _queue.removeFirst();
  });
  if (_current != null) {
    // a short vibration
    unawaited(HapticFeedback.mediumImpact());
    // from: 0 - start again, even if it was already played
    _controller.forward(from: 0);
  }
}
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/queue.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/queue.gif" alt="2 achievements one by one" width="360"/>
</a>
</div>
<br>
<br>

In SwiftUI, I needed a new `.id` for each card, otherwise the second one had no animation. Here the banner can be the same: it only reads the controller, and we start the controller from 0.

### Who says "unlocked"?

There are 2 different things: "this achievement **is** unlocked" and "it was unlocked **right now**". The first one is a state, we save it and show it in the list. The second one is an event, and only it needs a celebration.

So there is a separate stream for events:

{% highlight dart %}
void unlock(Set<Achievement> earned) {
  for (final achievement in Achievement.values) {
    // add returns false if it's already there
    if (earned.contains(achievement) && _unlocked.add(achievement)) {
      _unlocks.add(achievement);
    }
  }
}
{% endhighlight %}

If we looked only at the state, then after each launch of the app we would have to guess which achievements are new. With a stream there is nothing to guess.

> Why a loop over `Achievement.values` and not over `earned`? The order in the enum is from easy to hard, so the banners are always shown in this order.

### Above everything

In iOS, I needed a separate `UIWindow` to show the card above sheets. In Flutter, it's one line - `builder` of [`MaterialApp`](https://api.flutter.dev/flutter/material/MaterialApp/builder.html):

{% highlight dart %}
builder: (context, child) {
  return UnlockHost(unlocks: store.unlocks, child: child!);
},
{% endhighlight %}

`child` here is the whole [`Navigator`](https://api.flutter.dev/flutter/widgets/Navigator-class.html), with all screens, sheets and dialogs. `UnlockHost` puts it in a [`Stack`](https://api.flutter.dev/flutter/widgets/Stack-class.html), and the banner above it:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/sheet.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-23-achievement-animation-in-flutter/sheet.gif" alt="banner above a sheet" width="280"/>
</a>
</div>
<br>
<br>

The banner is also wrapped into [`IgnorePointer`](https://api.flutter.dev/flutter/widgets/IgnorePointer-class.html), so all taps go through it to the app. Remember, the user can be in the middle of a game.

## Pitfalls

I checked each of these in a test project.

1. **`disableAnimations` is not Reduce Motion.** On iOS, it's a separate flag, see step 7. Test this on both platforms, not on one.
2. **The controller becomes 20 times faster.** If the controller decides how long something is visible, use `AnimationBehavior.preserve`.
3. **`CurvedAnimation` in `build`.** It adds a listener to the controller, and only `dispose` removes it. I rebuilt such a widget 10 times and removed it from the screen - 10 listeners were still there. Create it once in a `State`, and dispose it there.
4. **Yellow underline.** Above the `Navigator`, there is no [`Material`](https://api.flutter.dev/flutter/material/Material-class.html), so a usual `Text` is red with a yellow line below. It's not a bug - this is how Flutter says "u forgot something". Wrap the banner into `Material`.
5. **A broadcast stream doesn't wait.** If nobody listens at the moment of the event, it's lost, and there is no banner. So the host should be on the screen before the first achievement can be unlocked.

## Conclusions

The same celebration, but another way to think. In SwiftUI, I describe the result, and the system finds the way to it. In Flutter, I hold the timeline in my hands, and give a slice of it to each part.

Which one is better? I don't know ;]. SwiftUI needs less code for one element. Flutter is easier when there are many of them and all should be in sync. But the main idea is the same everywhere: divide a complex thing into simple parts.

[download full source]({% link assets/posts/images/2026-12-23-achievement-animation-in-flutter/source/achievement_demo.zip %})

> There are no platform folders in the archive. Run `flutter create .` inside, and then `flutter run`.

## Related articles

* [Achievement unlocked - celebration animation in SwiftUI]({% post_url 2026-12-22-achievement-animation %}) - the same idea, but in SwiftUI
* [Draw in the canvas - do we really need this?]({% post_url 2026-12-21-draw-in-the-canvas %}) - how to draw badges, and math for a point on a circle
* [Battery indicator in flutter]({% post_url 2024-05-04-Battery-indicator-in-flutter %}) - `AnimatedContainer` and a blinking icon
* [Another language, same approach]({% post_url 2024-04-22-Another language, same approach %})
* [My first android animation]({% post_url 2022-04-01-my-first-android-animation %}) - particles on Android
* [Introduction into SwiftUI animations]({% post_url 2020-12-23-swiftUI-animation %})

## Resources

* [Animations in Flutter](https://docs.flutter.dev/ui/animations)
* [Staggered animations](https://docs.flutter.dev/ui/animations/staggered-animations) - the official name for "one timeline"
* [CustomPainter](https://api.flutter.dev/flutter/rendering/CustomPainter-class.html)
* [AnimationController](https://api.flutter.dev/flutter/animation/AnimationController-class.html)
* [Interval](https://api.flutter.dev/flutter/animation/Interval-class.html)
* [Curves](https://api.flutter.dev/flutter/animation/Curves-class.html)
* [TweenSequence](https://api.flutter.dev/flutter/animation/TweenSequence-class.html)
* [AccessibilityFeatures](https://api.flutter.dev/flutter/dart-ui/AccessibilityFeatures-class.html)
