---
layout: post
comments: true
title: "Draw in the canvas - do we really need this?"
categories: article
tags: [iOS, swift, SwiftUI, Canvas, drawing]
excerpt_separator: <!--more-->
comments_id: 127

author:
- kyryl horbushko
- another world
- 🇺🇦 Ukraine 🇺🇦
---

Recently I added achievements to 2 of my apps - [Yomori](https://yomoriapp.github.io) and [Coffee Mania]({% post_url 2023-12-01-coffee-mania %}). There are a lot of badges, and each of them should have its own look. I'm not a designer, and I don't want to keep a hundred images in the project. So I decided to draw them with code.
<!--more-->

And here comes the question. SwiftUI already has `Circle`, `Rectangle`, `Path`, stacks, overlays - we can build almost anything from them. Then why do we have one more tool, [`Canvas`](https://developer.apple.com/documentation/swiftui/canvas)? Do we really need this?

Let's check it on a real task. This is what we want to get - badges without a single image file:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/badges.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/badges.png" alt="badges with patterns" width="450"/>
</a>
</div>
<br>
<br>

Look at the background of each badge: coffee beans, steam, a compass, drops, dots. This pattern is the part that we will draw.

The plan:

1. **3 ways to do the same**
2. **Drawing, step by step**
3. **Pitfalls**
4. **So, do we need it?**

## 3 ways to do the same

Let's take the simplest pattern - a grid of dots. What are the options?

**An image.** Export a PNG and put it into assets. It works, but we need a new file for every pattern and every change. And if 2 badges should have beans in different places - it's 2 files.

**A lot of shapes.** One `Circle` for each dot:

{% highlight swift %}
GeometryReader { proxy in
  let step = proxy.size.width / CGFloat(count)
  ForEach(0..<count * count, id: \.self) { index in
    Circle()
      .fill(.brown)
      .frame(width: step * 0.8 * scale, height: step * 0.8 * scale)
      .position(
        // the remainder is a column, the result of division is a row
        x: (CGFloat(index % count) + 0.5) * step,
        y: (CGFloat(index / count) + 0.5) * step
      )
  }
}
{% endhighlight %}

It works too, and there is nothing new to learn. But each dot is a separate view. SwiftUI has to create it, place it, and compare it with the previous version on every update.

**A canvas.** One view, and we draw all dots inside:

{% highlight swift %}
Canvas { context, size in
  let step = size.width / CGFloat(count)
  let side = step * 0.8 * scale
  for index in 0..<count * count {
    let dot = Path(ellipseIn: CGRect(
      x: (CGFloat(index % count) + 0.5) * step - side / 2,
      y: (CGFloat(index / count) + 0.5) * step - side / 2,
      width: side,
      height: side
    ))
    context.fill(dot, with: .color(.brown))
  }
}
{% endhighlight %}

For SwiftUI it's a single view, no matter how many dots are inside.

The code has almost the same length, so for now it's not clear who is the winner. Let's draw something real, and then return to this question.

## Drawing, step by step

> I added comments to the snippets, so u can see what each line does. The real files have far fewer of them.

### Step 1 - First drawing

`Canvas` is available from iOS 15. It gives us 2 things:

- `context` - a "pencil", everything is drawn with it
- `size` - how much space we have

{% highlight swift %}
Canvas { context, size in
  // an ellipse inside of a square is a circle
  let circle = Path(ellipseIn: CGRect(x: 40, y: 40, width: 80, height: 80))
  // fill - paint everything inside the path
  context.fill(circle, with: .color(.orange))

  var line = Path()
  // move - put the pencil here, without drawing
  line.move(to: CGPoint(x: 40, y: 200))
  // addLine - draw from the current point to this one
  line.addLine(to: CGPoint(x: size.width - 40, y: 200))
  // stroke - draw only the contour
  context.stroke(line, with: .color(.brown), lineWidth: 6)
}
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/first.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/first.png" alt="first drawing with axes" width="300"/>
</a>
</div>
<br>
<br>

The point (0, 0) is in the **top left** corner, and Y goes **down**. At school it was going up, so this is easy to forget.

> A `Path` is only a description of a line, like a route on a map. Nothing appears on the screen until u call `fill` or `stroke`.

Order is important too: whatever is drawn later lies above everything drawn before.

I have a few patterns, so I moved the drawing into a separate type:

{% highlight swift %}
struct PatternPainter {
  let size: CGSize
  let color: Color
  // we will need it in step 7
  var seed = 0

  var center: CGPoint {
    CGPoint(x: size.width / 2, y: size.height / 2)
  }

  var radius: CGFloat {
    min(size.width, size.height) / 2
  }

  var shading: GraphicsContext.Shading {
    .color(color)
  }

  // Path wants a rect, but it's easier to think about a center and a radius
  func dot(at point: CGPoint, radius: CGFloat) -> Path {
    Path(ellipseIn: CGRect(
      x: point.x - radius,
      y: point.y - radius,
      width: radius * 2,
      height: radius * 2
    ))
  }
{% endhighlight %}

> [`GraphicsContext.Shading`](https://developer.apple.com/documentation/swiftui/graphicscontext/shading) - describes how to fill or stroke a path. We use a plain `.color`, but it can also be a gradient or an image.

All methods below are part of this type. And this is how we use it:

{% highlight swift %}
Canvas { context, size in
  PatternPainter(size: size, color: .coffee).halftone(&context)
}
{% endhighlight %}

> What is `&`? `GraphicsContext` is a struct, so a function receives a **copy** of it. When a parameter is marked as `inout`, the function works with the original, and Swift asks us to put `&` before the argument, to show that it can be changed.

### Step 2 - A regular pattern

Manga is often printed with *halftone* - dots of different sizes that look like a shadow from a distance. For us it's a grid, where the dot is smaller when it's farther from the center:

{% highlight swift %}
func halftone(_ context: inout GraphicsContext) {
  // distance between dots: 10 steps for the whole width
  let step = size.width / 10
  for row in 0...10 {
    for column in 0...10 {
      let spot = CGPoint(x: CGFloat(column) * step, y: CGFloat(row) * step)
      // 0 - in the center, 1 - at the edge
      let distance = hypot(spot.x - center.x, spot.y - center.y) / radius
      // max() - in the corners the distance is more than 1, so the radius would be negative
      let dotRadius = step * 0.4 * max(0, 1 - distance)
      context.fill(dot(at: spot, radius: dotRadius), with: shading)
    }
  }
}
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/halftone.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/halftone.gif" alt="halftone" width="250"/>
</a>
</div>
<br>
<br>

> `hypot(a, b)` - the length of the longest side of a right triangle, `√(a² + b²)`. This is a usual way to get the distance between 2 points.
>
> The drawing itself is static. In this demo and in the next one it's opened gradually, just to show the order.

Why do we divide by `radius`? The distance in points depends on the size of the badge, but the distance as a part of the radius doesn't. The same badge is small in a list and big on the details screen, so I don't use fixed sizes at all - only parts of the `size`.

### Step 3 - Around a circle

The next one is a compass: 16 rays from the center. To draw a ray, we need to know where it ends. We know the angle and the length, but `Path` wants `x` and `y`. This is where `cos` and `sin` can help:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/circle.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/circle.gif" alt="sin and cos" width="250"/>
</a>
</div>
<br>
<br>

- `cos` (blue) - how far to go horizontally
- `sin` (red) - how far to go vertically

Both return a value from -1 to 1, so we multiply it by the distance that we need:

{% highlight swift %}
func point(angle: Double, distance: CGFloat) -> CGPoint {
  CGPoint(
    // start from the center, otherwise we go around the top left corner
    x: center.x + cos(angle) * distance,
    y: center.y + sin(angle) * distance
  )
}
{% endhighlight %}

This is a function that u will use again and again - for clocks, charts, loaders.

{% highlight swift %}
func compass(_ context: inout GraphicsContext) {
  for index in 0..<16 {
    // every 4th ray is longer and thicker
    let isMajor = index.isMultiple(of: 4)
    var ray = Path()
    ray.move(to: center)
    ray.addLine(to: point(
      // the full circle is 2 * .pi, for 16 rays the step is .pi / 8
      angle: Double(index) * .pi / 8,
      distance: isMajor ? radius : radius * 0.7
    ))
    context.stroke(ray, with: shading, lineWidth: radius * (isMajor ? 0.04 : 0.02))
  }
}
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/compass.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/compass.gif" alt="compass" width="250"/>
</a>
</div>
<br>
<br>

> `cos` and `sin` work with **radians**, not degrees: 180° is `.pi`, 360° is `2 * .pi`. If u pass 90 instead of `.pi / 2`, there is no error, just a very strange picture ;].
>
> Angle 0 looks to the right, and because Y goes down, it grows **clockwise**.

I used the same approach to place sectors in [the stress indicator]({% post_url 2026-01-18-custom-indicator %}).

### Step 4 - Curves

Straight lines are easy, but steam and drops need curves. A curve has a start, an end, and one or two **control points**. The curve doesn't go through them - they work like magnets that pull the line to their side.

On the picture below, control points are red:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/curves.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/curves.png" alt="curves and control points" width="400"/>
</a>
</div>
<br>
<br>

- `addQuadCurve` - 1 control point, a simple arc. Each side of the drop is made with it
- `addCurve` - 2 control points, so the line can turn twice, like the letter S. This is our steam

The drop:

{% highlight swift %}
func drop(at point: CGPoint, radius: CGFloat) -> Path {
  // "minus" is up
  let tip = CGPoint(x: point.x, y: point.y - radius * 2.2)
  var path = Path()
  path.move(to: tip)
  // right side: from the tip down
  path.addQuadCurve(
    to: CGPoint(x: point.x + radius, y: point.y),
    control: CGPoint(x: point.x + radius * 0.3, y: point.y - radius)
  )
  // bottom: half of a circle, from right to left
  path.addArc(
    center: point,
    radius: radius,
    startAngle: .zero,
    endAngle: .degrees(180),
    clockwise: false
  )
  // left side: back to the tip
  path.addQuadCurve(
    to: tip,
    control: CGPoint(x: point.x - radius * 0.3, y: point.y - radius)
  )
  return path
}
{% endhighlight %}

> `clockwise: false`, but the arc goes through the bottom, so on the screen it **is** clockwise. This is not a mistake: the parameter is named for a system where Y goes up, and ours is flipped. If your arc goes to the wrong side - just change this value.

How to find values like `0.3` and `2.2`? No magic here - I tried different ones in the Preview until I liked the result.

> The steam is 7 lines with 2 curves in each, u can find it in the source code.

### Step 5 - Move and rotate one item

A coffee bean is an ellipse with a curve inside. Let's describe one bean, with its center at (0, 0):

{% highlight swift %}
func bean(length: CGFloat) -> Path {
  let width = length * 0.66
  // minus half of the size - so the center of the bean is at (0, 0)
  var path = Path(ellipseIn: CGRect(x: -width / 2, y: -length / 2, width: width, height: length))
  path.move(to: CGPoint(x: 0, y: -length / 2))
  path.addCurve(
    to: CGPoint(x: 0, y: length / 2),
    control1: CGPoint(x: width * 0.4, y: -length * 0.15),
    control2: CGPoint(x: -width * 0.4, y: length * 0.15)
  )
  return path
}
{% endhighlight %}

But we need a lot of them, in different places and with different angles. Should we recalculate every point? No. We can move and rotate the paper instead of the pencil:

{% highlight swift %}
var beanContext = context
beanContext.translateBy(x: point.x, y: point.y)
beanContext.rotate(by: angle)
beanContext.stroke(bean(length: length), with: shading, lineWidth: radius * 0.03)
{% endhighlight %}

The first line looks useless, but it's the most important one. A transform changes the context, and everything after it is drawn with this transform. Without a copy, the second bean would be moved from the place of the first one, the third - from the second, and so on.

`GraphicsContext` is a struct, so `var beanContext = context` gives us a copy. We change it, draw one bean, and forget about it. The original `context` stays clean, and the drawing still goes to the same canvas.

> If u worked with `CoreGraphics`, this replaces `saveGState()` and `restoreGState()`.

The order of commands also matters. In both cases below, the numbers are the same:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/transform.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/transform.gif" alt="order of transforms" width="400"/>
</a>
</div>
<br>
<br>

On the right we rotate first, so the axes (red) are rotated too, and "move right" doesn't mean right anymore. That's why the rule is simple: **translate, then rotate**.

> More about how transforms work inside, with matrices and math - in [2D transformation in iOS]({% post_url 2020-12-08-affineTransformation %}).

### Step 6 - Random

Now put beans in random places. Swift has everything for this:

{% highlight swift %}
CGFloat.random(in: 0...size.width)
{% endhighlight %}

I tried it, and at first it looked good. Then I changed the opacity:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/random.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/random.gif" alt="random beans jump on every redraw" width="250"/>
</a>
</div>
<br>
<br>

The beans are jumping! We change only the color, so why does it happen?

`Canvas` doesn't remember what it has drawn. When something that it uses is changed, SwiftUI runs the whole closure again, from an empty sheet. A new run means new random numbers, and so - new places.

### Step 7 - Seed

What we need is a *random that can be repeated*. Sounds strange, but this is how most generators work: they take a start number - a **seed** - and calculate all the next numbers from it. The same seed gives the same sequence, always. If u played Minecraft, it's the same thing - one seed, one world.

The system generator doesn't allow us to set a seed, so we need our own. The protocol `RandomNumberGenerator` wants only one method. For the math inside I took [SplitMix64](https://prng.di.unimi.it/splitmix64.c) - a small and fast generator:

{% highlight swift %}
struct SeededGenerator: RandomNumberGenerator {
  private var state: UInt64

  init(seed: Int) {
    // converts any Int, even a negative one, without a crash
    state = UInt64(truncatingIfNeeded: seed)
  }

  // SplitMix64, a well-known public domain algorithm.
  mutating func next() -> UInt64 {
    state &+= 0x9E37_79B9_7F4A_7C15
    var value = state
    value = (value ^ (value >> 30)) &* 0xBF58_476D_1CE4_E5B9
    value = (value ^ (value >> 27)) &* 0x94D0_49BB_1331_11EB
    return value ^ (value >> 31)
  }
}
{% endhighlight %}

U don't need to understand the numbers here, they are a part of the algorithm. The idea is simple: change the state, mix its bits well, return the result.

> `&+` and `&*` are the usual `+` and `*`, but they allow an *overflow*. If the result is too big for `UInt64`, the normal operator crashes the app, and this one just drops the extra bits. For mixing bits this is exactly what we want.
>
> `^` (XOR) compares 2 numbers bit by bit, `>>` moves bits to the right. `0x...` is a hexadecimal number, and `_` is only for reading.

Now we can pass it into the standard `random` functions, via the `using` parameter:

{% highlight swift %}
func beans(_ context: inout GraphicsContext) {
  // a new generator for each draw, but always with the same seed
  var generator = SeededGenerator(seed: seed)
  beans(&context, using: &generator)
}

func beans(_ context: inout GraphicsContext, using generator: inout some RandomNumberGenerator) {
  for _ in 0..<11 {
    let length = radius * CGFloat.random(in: 0.28...0.4, using: &generator)
    let point = randomPoint(using: &generator)
    let angle = Angle.degrees(.random(in: 0...180, using: &generator))

    // the same 4 lines from step 5
    var beanContext = context
    beanContext.translateBy(x: point.x, y: point.y)
    beanContext.rotate(by: angle)
    beanContext.stroke(bean(length: length), with: shading, lineWidth: radius * 0.03)
  }
}
{% endhighlight %}

> Why `&generator`? Each call of `next()` changes the state, so the function needs the original, not a copy. With a copy, we would get the same number every time.
>
> The second function is separate only to use it in the demo with the system generator, in your project one is enough.

The last question - where to get the seed? Each badge has an id, for example `firstSip`, so we can make a number from it:

{% highlight swift %}
extension String {
  // hashValue is different on every launch, so it can't be a seed.
  var patternSeed: Int {
    // for each symbol: multiply the previous result by 33 and add the code of the symbol
    unicodeScalars.reduce(5381) { ($0 &* 33) &+ Int($1.value) }
  }
}
{% endhighlight %}

The first idea is, of course, `hashValue`. But Swift adds a random value to it on each launch, for security reasons. So the beans would stay in place while the app is running, and move after a restart. This kind of bug is hard to notice.

The result:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/seed.gif">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-21-draw-in-the-canvas/seed.gif" alt="stable beans with a seed" width="250"/>
</a>
</div>
<br>
<br>

The opacity is changing, and the beans stay in place. Another id - another pattern, but also a stable one. And no image was created for this.

### Step 8 - On the badge

The pattern is ready, let's put it on a badge. Here `Canvas` works together with usual shapes:

{% highlight swift %}
ZStack {
  // 1. background
  badge.shape
    .fill(LinearGradient(colors: [palette.top, palette.bottom], startPoint: .top, endPoint: .bottom))
  // 2. our pattern
  Canvas { context, canvasSize in
    badge.pattern.draw(
      in: &context,
      size: canvasSize,
      color: palette.ink.opacity(0.35),
      seed: badge.id.patternSeed
    )
  }
  // cuts everything outside of the badge
  .clipShape(badge.shape)
  // 3. rim
  badge.shape
    .stroke(
      // Ends with the first color, otherwise the rim has a visible seam.
      AngularGradient(colors: palette.rim + palette.rim.prefix(1), center: .center),
      lineWidth: size * 0.05
    )
  // 4. symbol
  Image(systemName: badge.symbol)
    .font(.system(size: size * 0.34, weight: .bold))
    .foregroundStyle(.white)
    .shadow(color: .black.opacity(0.4), radius: size * 0.02, y: size * 0.015)
}
.frame(width: size, height: size)
{% endhighlight %}

`badge.pattern` is an `enum`, and its `draw` just calls the right method of the `PatternPainter`.

A few moments here:

- `clipShape` - `Canvas` is always a rectangle, so without it beans will be visible around the badge
- opacity is only `0.35` - the pattern should support the symbol, not fight with it
- `AngularGradient` goes around the circle, so its last color meets the first one. If they are different, there is a sharp line in this place

And we have the badges from the beginning of the article. A new one is just a line with an id, a symbol, a shape, a pattern and a palette.

## Pitfalls

1. **Random without a seed** - the picture will be different after each redraw.
2. **The order of `random` calls** - the sequence is always the same, but who takes which number depends on the order. Add one more `random` call in the middle, and everything after it is different.
3. **A seed is not forever** - Apple [warns](https://github.com/swiftlang/swift/blob/main/stdlib/public/core/FloatingPointRandom.swift) in the docs that the algorithm of `random(in:using:)` can change in a future version of Swift. For a decoration it's fine, but don't use it for something that must stay the same for years.
4. **Fixed sizes** - a 2 pt line looks good on a big badge and too heavy on a small one. Use parts of the `size`.
5. **VoiceOver** - for the system, everything inside of `Canvas` is one picture without a description. If it has a meaning, add `accessibilityLabel`. If it's only a decoration, use `accessibilityHidden(true)`.

## So, do we need it?

Remember the grid of dots from the beginning? I took both versions and changed the size of the dots on every frame, for 5 seconds. This is how much CPU the app used:

| Dots | `Circle` views | `Canvas` |
|---|---|---|
| 25 | 11 % | 11 % |
| 900 | 67 % | 12 % |

> It's a release build in the iOS 26.5 simulator, so on a real device the numbers will be different. Look at the difference, not at the values. U can repeat this on your phone - the comparison is the last item in the demo project.

With 25 dots there is no difference at all. With 900 dots, `Canvas` needs almost the same as before, and views need 5 times more.

So the answer is - it depends:

| Use `Canvas` | Use usual views and shapes |
|---|---|
| a lot of small elements | a few elements |
| a picture is generated by code | a picture is a simple shape |
| everything is redrawn on each frame | SwiftUI should animate it for u |
| it's one picture for the user | each element has its own tap or description |

And our badge uses both: `Canvas` for the pattern, shapes for everything else.

## Conclusions

`Canvas` is not a replacement for views, it's a tool for one job - to draw a lot, fast. A few simple things - a point on a circle, a copy of the context, a seed - and we have an endless number of patterns without a single image.

And if we can draw a picture that fast, we can draw a new one for each frame. This is already an animation - and a topic for [the next article]({% post_url 2026-12-22-achievement-animation %}).

[download full source]({% link assets/posts/images/2026-12-21-draw-in-the-canvas/source/CanvasDemo.zip %})

## Related articles

* [Achievement unlocked - celebration animation in SwiftUI]({% post_url 2026-12-22-achievement-animation %}) - the next part, where everything starts to move
* [2D transformation in iOS]({% post_url 2020-12-08-affineTransformation %}) - what is inside of translate and rotate
* [Visualise anything with SwiftUI Charts]({% post_url 2026-01-18-custom-indicator %}) - more angles and custom shapes
* [Introduction into SwiftUI animations]({% post_url 2020-12-23-swiftUI-animation %})
* [Animated background]({% post_url 2021-11-06-animated-background %})
* [My first android animation]({% post_url 2022-04-01-my-first-android-animation %}) - `Canvas`, but on Android

## Resources

* [Canvas](https://developer.apple.com/documentation/swiftui/canvas)
* [GraphicsContext](https://developer.apple.com/documentation/swiftui/graphicscontext)
* [GraphicsContext.Shading](https://developer.apple.com/documentation/swiftui/graphicscontext/shading)
* [Path](https://developer.apple.com/documentation/swiftui/path)
* [RandomNumberGenerator](https://developer.apple.com/documentation/swift/randomnumbergenerator)
* [SplitMix64](https://prng.di.unimi.it/splitmix64.c)
* [SF Symbols](https://developer.apple.com/sf-symbols/)
