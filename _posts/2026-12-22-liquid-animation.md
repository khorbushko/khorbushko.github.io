---
layout: post
comments: true
title: "Coffee that spills - liquid animation in SwiftUI"
categories: article
tags: [iOS, swift, SwiftUI, animation, SpriteKit, CoreMotion]
excerpt_separator: <!--more-->
comments_id: 130

author:
- kyryl horbushko
- another world
- 🇺🇦 Ukraine 🇺🇦
---

In [Coffee Mania]({% post_url 2023-12-01-coffee-mania %}) every drink has a picture: a mug or a glass with something tasty inside. The pictures were static, and I had an idea - what if the coffee moves when u tilt the phone? And if u tilt it too much, it spills.
<!--more-->

This is how it looks:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/mugs.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/mugs.gif" alt="mugs with liquid that tilts and spills" width="400"/>
</a>
</div>
<br>
<br>

Nobody asked for this feature, but it's hard to stop playing with it ;].

The plan:

1. **What we build**
2. **3 ways to animate**
3. **Liquid, step by step**
4. **In a real app**
5. **Pitfalls**

## What we build

As usual, divide it into simple parts. From back to front:

- **back of the mug** - a light background inside
- **liquid** - the only part that moves
- **drops** - appear when we spill
- **front of the mug** - the wall, the handle, a highlight

The mug itself is a simple drawing with `Canvas`, I described how to do this in [a separate article]({% post_url 2026-12-21-draw-in-the-canvas %}), so here we talk only about liquid.

> In the app, the pictures are SVG files, and the coffee was already painted there. If u just draw a moving liquid above, there will be 2 coffees in one mug. So I had to remove the liquid from each picture first. If u plan something like this, check your images before the code.

The front lies **above** the liquid, and this is a useful trick: the thick wall hides all small imperfections on the edges.

## 3 ways to animate

In [the previous article]({% post_url 2026-12-22-achievement-animation %}) we had 2 ways: by state (SwiftUI draws everything between 2 values) and by time (give me the time - I'll tell u where everything is). For confetti the second one was perfect, because we stored nothing.

But look at the coffee in a real mug. Where is its surface right now? It depends on where it was a moment ago, and how fast it was moving. And also on what the hand is doing, and nobody knows this in advance. There is no formula for this.

So we need the third way - **by simulation**. We remember the current position and speed, and on every frame move everything a little bit further. This is how games work.

And for games we have [SpriteKit](https://developer.apple.com/documentation/spritekit). It gives us a function that is called before each frame, and objects that can be moved. Exactly what we need.

> Can we do this with `Canvas` and `TimelineView`? Yes, but then the place for the stored state and the "next step" has to be invented by us. In SpriteKit it already exists.

## Liquid, step by step

> I added comments to the snippets, so u can see what each line does. The real files have far fewer of them.

### Step 1 - Flat liquid

2 new words here:

- **scene** ([`SKScene`](https://developer.apple.com/documentation/spritekit/skscene)) - a stage, everything happens on it
- **node** ([`SKNode`](https://developer.apple.com/documentation/spritekit/sknode)) - an actor on this stage. There are different types, and we take [`SKShapeNode`](https://developer.apple.com/documentation/spritekit/skshapenode), because it can draw any path

One node for the liquid, or a few if the drink has layers:

{% highlight swift %}
layerNodes = drink.layers.map { layer in
  let node = SKShapeNode()
  node.fillColor = UIColor(layer.color)
  // SpriteKit smooths only the stroke, a bare fill has jagged edges.
  node.strokeColor = node.fillColor
  node.lineWidth = 0.5
  return node
}
{% endhighlight %}

To show a scene in SwiftUI, there is [`SpriteView`](https://developer.apple.com/documentation/spritekit/spriteview):

{% highlight swift %}
SpriteView(
  scene: scene,
  // enough for a calm liquid, and cheaper than 60
  preferredFramesPerSecond: 30,
  // without this we get a black square above the mug
  options: [.allowsTransparency]
)
{% endhighlight %}

All my numbers are in a 100x100 space: the mug is from 17 to 73, its rim is at 24, and so on. It doesn't matter how big the mug is on the screen, the math is always the same. Before drawing, we convert the numbers into the real size:

{% highlight swift %}
private var transform: CGAffineTransform {
  // 3. move to the center of the scene
  CGAffineTransform(translationX: size.width / 2, y: size.height / 2)
    // 2. make it bigger, and flip Y
    .scaledBy(x: unit, y: -unit)
    // 1. (50, 50) is the center of our space, now it's (0, 0)
    .translatedBy(x: -50, y: -50)
}
{% endhighlight %}

Why the minus? In SwiftUI, Y goes **down**. In SpriteKit, it goes **up**, as at school. With `-unit` I can forget about this and think in the usual coordinates everywhere else.

> The steps are applied from the last line to the first one. If it looks strange, see [2D transformation in iOS]({% post_url 2020-12-08-affineTransformation %}).

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/flat.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/flat.png" alt="mug with flat liquid" width="240"/>
</a>
</div>
<br>
<br>

### Step 2 - Tilt

The first idea is to rotate the liquid. Let's compare:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/tilt.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/tilt.gif" alt="rotated liquid and moved surface" width="400"/>
</a>
</div>
<br>
<br>

On the left, the whole shape is rotated, and it goes out of the mug. The mug stays in its place, so the bottom of the liquid must stay too. Only **the top line** moves.

So take 41 points along the surface, and for each one calculate how much it goes up or down:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/columns.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/columns.png" alt="points of the surface" width="300"/>
</a>
</div>
<br>
<br>

The blue line is the calm surface, and the orange ones are the **lift** of each point. In the center it's 0, and the farther from the center, the bigger it is:

{% highlight swift %}
func top(ofLayer index: Int, at x: CGFloat, surface: LiquidSurface) -> CGFloat {
  // distance from the center, negative on the left
  let offset = x - Mug.midX
  // the tilt + the waves (step 4)
  let lift = offset * tan(surface.angle) + surface.ripple(at: offset / Mug.halfWidth)
  // for layers (step 5), it's 1 for the first one
  let share = pow(Self.deeperLayerShare, CGFloat(index))
  // minus, because Y goes down; max - can't be above the rim
  return max(tops[index] + surface.loss - lift * share, Mug.rim)
}
{% endhighlight %}

> Why `tan`? It answers the question "I went 10 steps to the side along a slope with this angle, how much higher am I now?". `10 * tan(angle)` is the answer.

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/tan.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/tan.png" alt="10 steps to the side with the angle of 20 degrees give 3.6 up" width="400"/>
</a>
</div>
<br>
<br>

Blue is the way to the side (`offset` in the code), orange is what we are looking for - the lift. On the left side `offset` is negative, so the lift is negative too, and the surface goes down.

> If u want to refresh `sin`, `cos` and `tan`, there is a very simple explanation with pictures [here](https://www.mathsisfun.com/sine-cosine-tangent.html). And [here](https://www.mathsisfun.com/algebra/trig-inverse-sin-cos-tan.html) is the way back: `arctan` (`atan` in code) takes the sides and returns the angle. We will need it in step 7.

> In code, `tan` expects radians, not degrees: `10 * tan(20 * .pi / 180)`.

What goes up on one side goes down by the same amount on the other, so the amount of coffee stays the same.

Then connect the points, add everything below them, and cut the result with the shape of the mug:

{% highlight swift %}
func path(ofLayer index: Int, surface: LiquidSurface) -> CGPath {
  let path = CGMutablePath()
  path.move(to: CGPoint(x: Mug.left, y: Mug.bottom))
  // the top line, from the left wall to the right one
  for point in 0...Self.pointCount {
    let x = Mug.left + (Mug.right - Mug.left) * CGFloat(point) / CGFloat(Self.pointCount)
    path.addLine(to: CGPoint(x: x, y: top(ofLayer: index, at: x, surface: surface)))
  }
  path.addLine(to: CGPoint(x: Mug.right, y: Mug.bottom))
  path.closeSubpath()
  // keep only the part that is inside the mug
  return path.intersection(Mug.interior)
}
{% endhighlight %}

> [`intersection`](https://developer.apple.com/documentation/coregraphics/cgpath/intersection(_:using:)) is available from iOS 16. In the app I calculate the bottom of the outline by hand, point by point. The result is the same, but the code is much longer.

For a straight line 2 points are enough. But soon there will be waves, and 41 points are for them.

### Step 3 - Spring

Now the surface follows the phone exactly, and it looks like a piece of plastic. A real liquid is late, then goes too far, then returns back. We already know something with the same behaviour - a spring:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/spring.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/spring.gif" alt="without and with a spring" width="400"/>
</a>
</div>
<br>
<br>

In the previous article we just wrote `.spring(...)`, and SwiftUI did everything. Here we make our own, and it's only a few lines:

{% highlight swift %}
struct Spring {
  // how fast it swings
  let frequency: CGFloat
  // how fast it calms down
  let damping: CGFloat
  var value: CGFloat = 0
  var velocity: CGFloat = 0

  mutating func move(to target: CGFloat, dt: CGFloat) {
    // the farther from the target, the stronger it pulls
    let pull = frequency * frequency * (target - value)
    // the faster it moves, the stronger it slows down
    let friction = 2 * damping * frequency * velocity
    // forces change the speed
    velocity += (pull - friction) * dt
    // the speed changes the position
    value += velocity * dt
  }
}
{% endhighlight %}

`dt` is the time since the previous step, in seconds. On each step we ask: "how much could change during this short time?".

Why does it go past the target? At the target `pull` is 0, but `velocity` is not. The surface still moves, like a swing at its lowest point. That's why we have to store the speed: with the position only, this is impossible.

> `damping` has the same meaning as `dampingFraction` in the SwiftUI spring: `1` - no bounce, `0` - never stops. For a badge I used `0.6`, and here it's `0.22`, because coffee swings for much longer.

Now connect it to the frames. SpriteKit calls [`update`](https://developer.apple.com/documentation/spritekit/skscene/update(_:)) once before each of them:

{% highlight swift %}
override func update(_ currentTime: TimeInterval) {
  // time since the previous frame; on the first one it's 0
  let dt = min(CGFloat(currentTime - (lastUpdate ?? currentTime)), 0.1)
  lastUpdate = currentTime

  // where is the phone now?
  let tilt = tilt()
  // move the surface, and find out how many drops we lost
  let count = surface.update(tilt: tilt, dt: dt)
  for _ in 0..<count {
    addDrop(tilt: tilt)
  }
  moveDrops(tilt: tilt, dt: dt)
  // give new paths to the nodes
  redraw()
}
{% endhighlight %}

This is the whole "engine": read the input, move the world, draw it.

And the target of the spring is the tilt of the phone, but softer:

{% highlight swift %}
private static func slope(for tilt: Tilt) -> CGFloat {
  // softening is 0.5, maxAngle is 20 degrees
  min(max(tilt.angle * Constants.softening, -Constants.maxAngle), Constants.maxAngle)
}
{% endhighlight %}

In reality, the surface is always horizontal, so the honest value is `1`, not `0.5`. But then the mug looks half empty even with a small tilt. This is a picture, not a physics lesson, so I use the half.

### Step 4 - Waves

The surface moves, but it's still a straight line. Let's add waves:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/ripples.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/ripples.gif" alt="without and with waves, 2 times slower" width="400"/>
</a>
</div>
<br>
<br>

*(2 times slower than in the app)*

A wave is `cos` along the surface, and its height is one more spring. There are 2 of them, a wide one and a narrow one:

{% highlight swift %}
/// `position` is -1 at the left wall and 1 at the right one.
func ripple(at position: CGFloat) -> CGFloat {
  // convert -1...1 into 0...pi
  let phase = (position + 1) / 2 * .pi
  // 2 and 3 - how many half-waves are between the walls
  let height = ripples[0].value * cos(2 * phase) + ripples[1].value * cos(3 * phase)
  // normally 1, I use it only to turn the waves off for the demo
  return height * rippleScale
}
{% endhighlight %}

Why exactly 2 and 3? With whole numbers, the wave goes up as much as it goes down. With 2.5, the mug would get some free coffee on each wave.

Who makes the waves? The movement of the surface itself. When it swings, it pushes the springs of the waves, and they always want to return to 0:

{% highlight swift %}
let push = slope.velocity * 60 + shake * 120
ripples[0].velocity += push * dt
// another direction and strength, so the waves are not the same
ripples[1].velocity -= push * 0.7 * dt
for index in ripples.indices {
  ripples[index].move(to: 0, dt: dt)
  // not higher than maxRipple, otherwise it's a storm
  ripples[index].value = min(max(ripples[index].value, -Constants.maxRipple), Constants.maxRipple)
}
{% endhighlight %}

> `60`, `120`, `0.7` - these numbers are not from a physics book. I changed them until I liked the result.

### Step 5 - Layers

A latte has milk foam, milk, and coffee. For each layer there is a color and its own level:

{% highlight swift %}
static let latte = Drink(layers: [
  Layer(color: Color(hex: 0xddd2c0), top: 30),
  Layer(color: Color(hex: 0xb99b74), top: 39),
  Layer(color: Color(hex: 0x4a2f1c), top: 53)
])
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/latte.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/latte.gif" alt="latte with 3 layers" width="240"/>
</a>
</div>
<br>
<br>

If all layers have the same angle, it looks like a striped flag. Deeper layers should be calmer, and this is what `share` from step 2 does:

{% highlight swift %}
// 1 for the first layer, 0.7 for the second, 0.49 for the third
let share = pow(Self.deeperLayerShare, CGFloat(index))
{% endhighlight %}

Every layer is drawn down to the bottom of the mug, and the next one just covers it.

### Step 6 - Drops

My favorite part. When the tilt is more than 35 degrees, or the phone is shaken, drops leave the mug:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/spill.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/spill.gif" alt="coffee spills" width="240"/>
</a>
</div>
<br>
<br>

First, when does the next drop fly? `dropProgress` grows with time, and when it reaches 1 - it's time:

{% highlight swift %}
// the bigger the tilt, the more drops
let dropsPerSecond = isShaken ? 14 : 5 + 10 * min(excess, 0.7)
dropProgress += dropsPerSecond * dt
guard dropProgress >= 1 else {
  return 0
}
dropProgress -= 1
// a bit less coffee in the mug
loss += Constants.lossPerDrop
return 1
{% endhighlight %}

`loss` moves the whole surface down (it was in step 2), but not lower than 4 points. When the phone is straight again, the mug slowly refills. I wish my real one could do this.

A drop starts at the surface near the wall, and has to jump **over the rim**. If its speed is random, some drops will fly through the wall. So choose the height, and calculate the speed from it:

{% highlight swift %}
// up to the rim, and a bit higher
let height = start.y - Mug.rim + .random(in: 6...10)
let gravity = Constants.gravity * max(cos(tilt.angle), 0.4)
// the speed that is needed to reach this height
let up = (2 * gravity * height).squareRoot()
// 8 points to the side - enough to pass the wall
let sideways = 8 * gravity / up * .random(in: 0.9...1.2)
{% endhighlight %}

> `v = √(2gh)` - this one **is** from a physics book. The same speed that an object gets when it falls from the height `h`.

Then each drop lives its own life, and the idea is the same as in the spring: forces change the speed, the speed changes the position:

{% highlight swift %}
// gravity is tilted together with the phone
drops[index].velocity.dx += Constants.gravity * sin(tilt.angle) * dt
drops[index].velocity.dy += Constants.gravity * cos(tilt.angle) * dt
drops[index].position.x += drops[index].velocity.dx * dt
drops[index].position.y += drops[index].velocity.dy * dt
drops[index].age += dt
{% endhighlight %}

After 1 second, the drop is removed together with its node.

> Compare it with sparks and confetti: there we calculated the position from time and stored nothing. Here the gravity depends on the hand of the user, so we have to store the position and the speed of each drop.

The drops fly outside of the mug, so the scene must be bigger than the mug - in my case by 20 points on each side. Everything outside of the scene is cut.

### Step 7 - Real tilt

Until now the tilt was just a number. Let's take it from the phone. [`CMMotionManager`](https://developer.apple.com/documentation/coremotion/cmmotionmanager) from CoreMotion gives us 2 useful things:

- [`gravity`](https://developer.apple.com/documentation/coremotion/cmdevicemotion/gravity) - where is "down" for the phone
- [`userAcceleration`](https://developer.apple.com/documentation/coremotion/cmdevicemotion/useracceleration) - how the user moves it, without gravity

{% highlight swift %}
init(gravityX: Double, gravityY: Double, shake: Double) {
  // how much of the gravity goes along the screen
  let strength = (gravityX * gravityX + gravityY * gravityY).squareRoot()
  // Gravity has no direction along the screen when the phone lies flat.
  let weight = min(max((strength - 0.2) / 0.3, 0), 1)
  // atan2 turns a direction into an angle, it's the arctan from step 2
  self.init(angle: atan2(gravityX, -gravityY) * weight, shake: shake)
}
{% endhighlight %}

CoreMotion also has ready angles - pitch, roll and yaw. But we need only one question answered: where is "down" on the screen? `gravity` is exactly the answer.

And why `weight`? Put the phone on a table. "Down" is now behind the screen, and `gravityX` and `gravityY` are almost 0. The angle between two tiny numbers is random, and the coffee would go crazy. So when the phone is almost flat, the angle smoothly goes to 0.

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/phone.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/phone.gif" alt="the surface follows the tilt of the phone" width="220"/>
</a>
</div>
<br>
<br>

> The simulator has no sensors, so the tilt in all GIFs here is simulated. In the source code there is a screen with a slider, and on a real iPhone u can switch it to the sensor.

### Step 8 - Reduce Motion

As with [the celebration]({% post_url 2026-12-22-achievement-animation %}), some people don't want things to move. Here it's simple - the same shape, but drawn once and without a scene:

{% highlight swift %}
ZStack {
  MugBack()
  if reduceMotion {
    StillLiquidView(drink: drink)
  } else {
    LiquidView(drink: drink, surface: surface, tilt: tilt)
  }
  MugFront()
}
{% endhighlight %}

`StillLiquidView` is a small `Canvas` with the same `LiquidShape`. The shape knows nothing about SpriteKit, so we can draw it anywhere.

## In a real app

One mug is easy. In Coffee Mania there are more than 10 of them on the screen, and here the real life begins.

**One sensor for all.** Apple [asks](https://developer.apple.com/documentation/coremotion/cmmotionmanager) to create only one `CMMotionManager` for the app. So it's shared, and counts how many views need it:

{% highlight swift %}
func start() {
  userCount += 1
  // only the first one really starts it
  guard userCount == 1,
    isAvailable else {
    return
  }
  manager.deviceMotionUpdateInterval = 1 / 30
  manager.startDeviceMotionUpdates()
}

func stop() {
  userCount -= 1
  // and only the last one stops
  guard userCount == 0 else {
    return
  }
  manager.stopDeviceMotionUpdates()
}
{% endhighlight %}

**Pause everything that is not visible.** The scene works all the time, even if nobody sees it. In the app it runs only when all of this is true:

{% highlight swift %}
private var isRunning: Bool {
  isOnScreen && isScrolledIntoView && !isPaused && scenePhase == .active
}
{% endhighlight %}

`isScrolledIntoView` comes from [`onScrollVisibilityChange`](https://developer.apple.com/documentation/swiftui/view/onscrollvisibilitychange(threshold:_:)), iOS 18.

**Don't draw the same picture.** When the phone lies on a table, the surface doesn't move. If the difference with the previous frame can't be seen, the app doesn't create new paths.

**Blink.** SpriteKit needs a few frames before the first picture appears, and for this moment the mug is empty. In a list it's very noticeable. The solution is `StillLiquidView` from step 8: show it first, and hide it when the scene is ready.

**Tests.** `LiquidSurface` has no UI inside, only numbers. So we can check the "physics" without a phone and without a screen:

{% highlight swift %}
func testSpillsOnlyPastTheThreshold() {
  var surface = LiquidSurface()
  XCTAssertEqual(run(&surface, degrees: 30, seconds: 5), 0)
  XCTAssertGreaterThan(run(&surface, degrees: -50, seconds: 1), 2)
}
{% endhighlight %}

`run` is a helper that calls `update` 30 times for each second. So 5 seconds of holding a mug take a moment.

> And to be honest: this is not a real fluid simulation. It's a line that behaves like a liquid. For a small picture nobody will see the difference, and it costs much less.

## Pitfalls

1. **Big `dt`.** The user leaves the app and returns after a minute, so `dt` is 60 seconds. For a spring it's a disaster. I checked with a target of `10`: with `dt` of 1/30 the spring calmly comes to 10, and with 1 second the values are 810, -66388, 5510723... So `dt` is limited to 0.1 seconds, and even this is divided into small steps of 1/120.
2. **Jagged edges.** `SKShapeNode` smooths only the stroke, not the fill. Add a thin stroke of the same color.
3. **Black square.** `backgroundColor = .clear` in the scene is not enough, `SpriteView` also needs `.allowsTransparency`.
4. **Synchronous drops.** All mugs have the same tilt, so they spill at the same moment, like a team of synchronized swimmers. Start each one with a random `dropProgress`.
5. **No sensors in the simulator.** `deviceMotion` is `nil` there. Think in advance how u will test: I pass the tilt as a closure, so it can be a sensor, a slider or a script.

The edge under a magnifier (pitfall 2), only fill and fill with stroke:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/edges.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/edges.png" alt="edge without and with a stroke" width="300"/>
</a>
</div>
<br>
<br>

And the black square (pitfall 3):

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/background.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-22-liquid-animation/background.png" alt="scene without and with transparency" width="400"/>
</a>
</div>
<br>
<br>

## Conclusions

The whole liquid is a line of 41 points, 3 springs and a few drops. Nothing here is complex on its own.

And now we have all 3 ways to animate:

- **by state** - one element goes from A to B
- **by time** - a lot of elements, and everything is known in advance
- **by simulation** - the next moment depends on the previous one, and on the user

[download full source]({% link assets/posts/images/2026-12-22-liquid-animation/source/LiquidDemo.zip %})

## Related articles

* [Achievement unlocked - celebration animation in SwiftUI]({% post_url 2026-12-22-achievement-animation %}) - animation by state and by time
* [Draw in the canvas - do we really need this?]({% post_url 2026-12-21-draw-in-the-canvas %}) - paths, curves and drawing with code
* [Introduction into SwiftUI animations]({% post_url 2020-12-23-swiftUI-animation %}) - implicit and explicit animations, transitions
* [100 + 1]({% post_url 2021-10-10-real-world-animation %}) - particles with `CAEmitterLayer`
* [2D transformation in iOS]({% post_url 2020-12-08-affineTransformation %}) - math behind translate, rotate and scale
* [Coffee Mania]({% post_url 2023-12-01-coffee-mania %}) - the app where this coffee lives
{% assign next_part = site.posts | where: "slug", "liquid-waves-and-pour" | first %}{% if next_part %}* [{{ next_part.title }}]({{ next_part.url }}) - the next part: waves that never stop, and pouring{% endif %}

## Resources

* [Sine, Cosine, Tangent](https://www.mathsisfun.com/sine-cosine-tangent.html)
* [Inverse Sine, Cosine, Tangent](https://www.mathsisfun.com/algebra/trig-inverse-sin-cos-tan.html)
* [SpriteView](https://developer.apple.com/documentation/spritekit/spriteview)
* [SKScene](https://developer.apple.com/documentation/spritekit/skscene)
* [SKShapeNode](https://developer.apple.com/documentation/spritekit/skshapenode)
* [CMMotionManager](https://developer.apple.com/documentation/coremotion/cmmotionmanager)
* [CMDeviceMotion](https://developer.apple.com/documentation/coremotion/cmdevicemotion)
* [Motion, Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/motion)
