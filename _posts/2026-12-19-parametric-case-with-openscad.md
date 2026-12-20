---
layout: post
comments: true
title: "OpenSCAD - look closer"
categories: article
tags: [openscad, 3D printing, Raspberry Pi Pico, hardware]
excerpt_separator: <!--more-->
comments_id: 125

author:
- kyryl horbushko
- another world
- 🇺🇦 Ukraine 🇺🇦
---

Every hardware project has the same moment: everything works on the table, all wires are in place, and then u need to put it somewhere. A box from the store never fits, so the best option is to make your own.
<!--more-->

Some time ago I wrote about [arduino]({% post_url 2021-01-04-hello-arduino %}) and about [building a car]({% post_url 2021-12-01-building-a-car-toy %}), where all components were simply visible from every side. This time the device is different - a small handheld gadget that reads muscle activity (EMG) and shows it on a screen. It has a battery inside and it's used next to a person, so it needs a real case.

I'm a programmer, so instead of moving shapes with a mouse I prefer to describe them with code. [OpenSCAD](https://openscad.org) does exactly this: a model is a text file, with variables, modules and conditions. U can put it into git, see a diff, and change the size of a battery in one line.

> I already wrote about the basics of OpenSCAD [here]({% post_url 2024-12-04-draw this, draw that %}) - what it is, and how to draw simple shapes with it. If u never tried it, start from that post. In this one, let's look closer and build something real.

In this article, we will go through the whole process:

1. **Components and tools**
2. **Choosing a layout**
3. **Design, step by step**
4. **Export and print**
5. **Putting it together**
6. **Pitfalls**

The result that we want to get:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/closed_a.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/closed_a.png" alt="the case, closed" width="550"/>
</a>
</div>
<br>
<br>

## Components and tools

The case is always built around something, so first - the list of **components** that should be inside:

| Component | Size, mm |
|---|---|
| Raspberry Pi Pico 2 W | 51 x 21 x 1 |
| Pimoroni LiPo SHIM for Pico | 21 x 21 x 7 |
| 1.8" LCD module for Pico | 52 x 34.5 |
| ADS1115 (16-bit ADC) | 27.7 x 17 |
| MyoWare 2.0 Muscle Sensor + Cable Shield | 37.6 x 35.9 x 15 |
| LiPo battery, 1000 mAh | up to 53 x 30 x 10 |
| Push button | 6 x 6 x 5 |

The Pico, the SHIM and the LCD are stacked on the same pins, so for us it's one solid block. 

**Tools:**

* Calipers - the most important one
* 3D printer
* Small screwdriver and 2 self-tapping screws M2 x 8

**Soft:**

* [OpenSCAD](https://openscad.org/downloads.html) - 2024 or newer
* Any slicer - PrusaSlicer, Bambu Studio, OrcaSlicer or Cura

> Sizes in the table are for my parts. The same module from another seller can be a few millimeters different, so always measure what u have.

## Choosing a layout

Before any code, I had to decide how the parts are placed. I ended up with 2 options:

* **A, slim** - the sensor is beside the screen, 115 x 43 x 35 mm
* **B, compact** - the sensor is under the screen, 70 x 43 x 53 mm

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/exploded_a.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/exploded_a.png" alt="option A, exploded view" width="330" style="padding:10px"/>
</a>
<a href="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/exploded_b.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/exploded_b.png" alt="option B, exploded view" width="240" style="padding:10px"/>
</a>
</div>
<br>
<br>

Option B takes less space on the table, but it's thick, harder to assemble, and the battery is right under the Wi-Fi antenna, so the signal can be weaker. Option A is longer, but everything is visible during assembly. 

That's why A is the main one, and we will use it below. But both of them live in the same file, and this is a nice part of the "code" approach - the second layout is just a few conditions.

## Design, step by step

> I added comments to the snippets, so u can see what each command does. The real file has far fewer of them.

### Step 1 - Agree on coordinates

It sounds boring, but this step saves a lot of time later. I put it at the very top of the file:

{% highlight c++ %}
// X = length (x=0 is the USB wall), Y = width (0 is the centre line), Z = height (0 is the inner floor).
{% endhighlight %}

Two decisions are important here:

- `Y = 0` is the centre line. The case is symmetrical, so we can describe one side and mirror it.
- `Z = 0` is the **inner** floor, not the bottom of the case. If we change the thickness of the floor, parts inside don't move.

### Step 2 - Describe parts with parameters

Every measured size becomes a variable. No magic numbers in the geometry, at least for things that can change:

{% highlight c++ %}
/* [What to show] */
// what to draw; the list in brackets becomes a dropdown
part = "assembly"; // [assembly, exploded, body, lid, tray, power_cap, button_cap, fit_test, components]
// layout; "A:Slim" means value A with the label Slim
variant = "A"; // [A:Slim - sensor beside the screen, B:Compact - sensor under the screen]

/* [Case] */
// thickness of side walls
wall = 2.0;
// thickness of the floor
floor_t = 2.0;
// thickness of the lid
lid_t = 2.0;
// free space inside, across the case
inner_w = 39.0;
// radius of the outer corners
corner_r = 5.0;
// Gap around parts. Raise by 0.1 if your printer makes tight holes.
fit = 0.3;

/* [Battery (largest size that must fit)] */
// length
bat_l = 53.0;
// width
bat_w = 30.0;
// height
bat_h = 10.0;
// free space above the battery, up to the tray
bat_gap = 0.5;
{% endhighlight %}

Comments here are not just comments. OpenSCAD reads them and builds a UI for us: `/* [Case] */` is a section, and a list in brackets after a value is a dropdown. Open **Window -> Customizer** and u can play with the model without touching the code.

The most useful variable is `fit` - the gap between a part and the plastic around it. A printer never gives u the exact size, so a hole of 21 mm for a part of 21 mm simply won't work. With one variable for the main gaps, we can adjust the model to another printer in a second.

For the screen stack, I measure everything from the front glass:

{% highlight c++ %}
/* [Screen + SHIM + Pico stack] */
// length of the screen board
lcd_l = 52.0;
// width of the screen board
lcd_w = 34.5;
// Front of the screen to the back of its board
lcd_h = 4.8;
// Front of the screen to the middle of the USB socket
usb_depth = 19.1;
// Front of the screen to the middle of the SHIM power button
shim_btn_depth = 11.8;
{% endhighlight %}

Why from the glass? Because the glass is what touches the lid. Everything else in this stack - USB, power button - hangs below it at a fixed distance.

> Datasheets describe one board, but not your stack after soldering. My first values for `usb_depth`, `shim_btn_depth` and for the height of the sensor were estimated. Don't repeat this - take calipers 📏 and measure them before printing.
> 
> For simplicity I didn't put here all params - check source code for more.

Before moving forward - below few schemes that together describe how each param is related in between - this information leads our math and so drawings:

<iframe
  src="{{ site.baseurl }}/assets/posts/images/2026-12-19-parametric-case-with-openscad/EMG Enclosure Schematic Viewer.html"
  title="EMG Enclosure Schematic Viewer"
  width="100%"
  height="760"
  style="border: 1px solid #d4d4d4; border-radius: 8px; padding: 4px;"
  loading="lazy">
</iframe>

<a href="{{ site.baseurl }}/assets/posts/images/2026-12-19-parametric-case-with-openscad/EMG Enclosure Schematic Viewer.html" target="_blank" rel="noopener">
  Open interactive EMG Enclosure Schematic Viewer
</a>


In complete file I aslo declare `Hidden` section - a section that holds not-customizable params, but still available to modules/geometry.

> In OpenSCAD, `/* [Hidden] */` is a Customizer section comment that hides any variables declared after it from the Customizer panel
> 
> there is also `$fn` value - *fragment number*: sets how many straight segments/facets are used to draw a full circle, arc, cylinder, or sphere. 32 to 64 provide for us smooth shape. We use 48.


### Step 3 - Let the case calculate itself

Now the best part. We don't set the length and the height of the case, we derive them from components:

{% highlight c++ %}
// true for layout A, false for B
slim = variant == "A";
// the screen starts right after the USB gap
lcd_x = usb_gap;
// start of the battery bay: after the screen (A) or near the wall (B)
// "condition ? a : b" is a short form of if/else
bay_x = slim ? lcd_x + lcd_l + 1.8 : 1.0;
// the ADC starts 0.5 mm after the start of the bay
ads_x = bay_x + 0.5;
// inner length: just a sum of everything along X
inner_l = slim ? ads_x + ads_w + 1.5 + sensor_l : lcd_x + lcd_l + 11.7;
// the sensor is placed from the far wall, with a 0.5 mm gap
sensor_x = inner_l - sensor_l - 0.5;
// bottom of the tray: battery + gap
tray_z = bat_h + bat_gap;
// top of the tray, the sensor stands here
sensor_z = tray_z + tray_t;
// inner height: max() takes the tallest candidate
inner_h = slim ? max(sensor_z + sensor_h + 0.5, stack_h + 2, sensor_z + jack_up + jack_h / 2 + 0.4) : sensor_z + sensor_h + stack_h + 0.5;
{% endhighlight %}

Read it like a sentence: the battery is on the floor, the tray is above the battery, the sensor is above the tray. If the battery becomes 2 mm thicker, the tray, the sensor, the hole for the jack and the lid move up together.

`max` in `inner_h` is also interesting. The slim case has 3 candidates for the height: the sensor, the screen stack, and the hole for the 3.5 mm jack. With my values the winner is the jack hole - 31 mm, while the sensor needs only 27.6 mm.

To see the final size, print it to the console:

{% highlight c++ %}
// prints a value to the console, [x, y, z] is a vector
// 2 * wall - because there is a wall on both sides
echo(outer = [inner_l + 2 * wall, inner_w + 2 * wall, inner_h + floor_t + lid_t]);
{% endhighlight %}

> `echo()` - prints values, text, and expressions to the Console window (or terminal) during preview/render for debugging

{% highlight console %}
ECHO: outer = [114.9, 43, 35]
{% endhighlight %}

### Step 4 - Add a few helpers

The standard `cube` wants a position and a size, but when u think about a case, u think "from here to here". So I made small helpers:

{% highlight c++ %}
// module - like a function, but it creates a shape
module rbox(x0, x1, w, z0, z1, r) {
    // translate moves the shape up to z0
    // linear_extrude pulls a flat 2D shape up, here by z1 - z0
    translate([0, 0, z0]) linear_extrude(z1 - z0)
        // square draws a rectangle, smaller by r on each side
        // offset(r) grows it back by r and makes corners round
        translate([x0 + r, -w / 2 + r]) offset(r) square([x1 - x0 - 2 * r, w - 2 * r]);
}
// cube draws a box of a given size, translate moves its corner
module box(x0, x1, y0, y1, z0, z1) { translate([x0, y0, z0]) cube([x1 - x0, y1 - y0, z1 - z0]); }
// children() draws whatever is passed to the module
// mirror([0, 1, 0]) flips the second copy along Y
module mirror_y() { children(); mirror([0, 1, 0]) children(); }
{% endhighlight %}

- `rbox` - a box with rounded corners. The trick is in `offset(r)`: take a smaller rectangle and grow it, corners become round. It's also much faster than `minkowski`.
- `box` - a simple box from point to point.
- `mirror_y` - draws children twice, on both sides of the centre line. `children()` is like a closure that u pass into a function.

### Step 5 - Model the real components

Before the case, I made simplified copies of the real parts. They will never be printed, but they show if something collides.

{% highlight c++ %}
// color changes only the preview, not the printed part
// box takes pairs: from-to for X, then Y, then Z
module c_battery() { color("#b9bdc2") box(bay_x + 0.8, bay_x + 0.8 + bat_l, -bat_w / 2, bat_w / 2, 0.05, bat_h); }
{% endhighlight %}

The same for the screen stack, ADS1115, the sensor and the button:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/components.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/components.png" alt="simplified components" width="450"/>
</a>
</div>
<br>
<br>

No details needed - a chip can be a black box, literally ;]. Only outer sizes, connectors and holes are important.

Later, these copies can work as a simple test. Ask OpenSCAD to draw only the common volume of 2 parts:

{% highlight c++ %}
// intersection keeps only the volume that both shapes share
intersection() { tray(); c_sensor(); }
{% endhighlight %}

If the result is empty, the parts don't collide.

### Step 6 - Build the body

The body is a typical example of how to think in OpenSCAD - add everything that is plastic, then cut everything that is air:

1. take a big rounded box and subtract a smaller one - this is a shell
2. add supports for the battery, the screen and the screws
3. cut the openings

The shell:

{% highlight c++ %}
// difference takes the first shape and cuts all the next ones
difference() {
    // first: the outer box, bigger by the wall on each side
    rbox(-wall, inner_l + wall, inner_w + 2 * wall, -floor_t, inner_h, corner_r);
    // second: the empty space inside
    rbox(0, inner_l, inner_w, 0, inner_h + 1, corner_r - wall);
}
{% endhighlight %}

Look at the details: the inner radius is `corner_r - wall`, so the wall has the same thickness in the corners. And the inner box is 1 mm higher than needed (`inner_h + 1`). If both shapes end on the same plane, OpenSCAD can't decide what to do with this zero-thickness surface, and u will see flickering in the preview.

> For the same reason there is a tiny `e = 0.01` in the code. When 2 parts should be merged, they must overlap at least a bit, not just touch.

Then, openings for USB, for the power button and for the jack:

{% highlight c++ %}
// USB: a box that goes through the whole wall, with 1 mm extra
box(-wall - 1, 1, -usb_w / 2, usb_w / 2, usb_z - usb_h / 2, usb_z + usb_h / 2);
// power button: 8 x 4 mm hole in the same wall
box(-wall - 1, 1, -4, 4, shim_btn_z - 2, shim_btn_z + 2);
// jack: rotate turns the cylinder, so it goes along X
// for repeats for s = -1 and s = 1, so we have 2 cylinders
// hull joins them into one oval hole
translate([inner_l - 1, 0, jack_z]) rotate([0, 90, 0]) hull() for (s = [-1, 1])
    // cylinder: d - diameter, h - height (here - depth of the cut)
    translate([s * (jack_h - jack_w) / 2, 0, 0]) cylinder(d = jack_w, h = wall + 2);
{% endhighlight %}

The hole for USB is bigger than the socket (12.5 x 7.5 mm), because the plastic housing of the cable should go in too. This is easy to forget.

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/body.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/body.png" alt="the body" width="500"/>
</a>
</div>
<br>
<br>

### Step 7 - Avoid supports

The screen board should lie on something. The obvious solution is a small shelf on the wall, but a horizontal shelf prints in the air, so the slicer will add supports, and u will spend an evening removing them from a narrow box.

Instead, we can make the bottom of the shelf with a 45 degree angle. Each layer is slightly bigger than the previous one, and the printer can handle this without any help:

{% highlight c++ %}
module lcd_seat(x0, x1) {
    // outer edge: the wall, with a tiny overlap
    y1 = inner_w / 2 + e;
    // inner edge: 2.2 mm under the board
    y0 = lcd_w / 2 - 2.2;
    // make the same on both sides, then cut a place for the board
    mirror_y() difference() {
        // hull wraps 2 boxes into one solid shape
        hull() {
            // the shelf
            box(x0, x1, y0, y1, lcd_back_z - 1.2, lcd_back_z + 1.8);
            // a 0.1 mm strip on the wall, lower than the shelf
            box(x0, x1, y1 - 0.1, y1, lcd_back_z - 1.2 - (y1 - y0), lcd_back_z);
        }
        // the board itself + fit on each side, this will be cut
        box(lcd_x - fit, lcd_x + lcd_l + fit, -lcd_w / 2 - fit, lcd_w / 2 + fit, lcd_back_z, inner_h);
    }
}
{% endhighlight %}

`hull` wraps 2 boxes like a rubber band: the shelf itself and a thin strip lower on the wall. The drop is equal to the width of the shelf, `y1 - y0`, so we get exactly 45 degrees. The last `box` cuts a place for the board.

### Step 8 - Make a tray

The tray is above the battery. It does 2 jobs: holds the ADC and the sensor, and keeps the battery in place.

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/tray.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/tray.png" alt="the tray" width="450"/>
</a>
</div>
<br>
<br>

The ADS1115 has 2 mounting holes, so it sits on 2 pegs. The other side just lies on posts of the same height:

{% highlight c++ %}
// for s = -1 and s = 1: one peg on each side of the centre
// translate moves both cylinders to the mounting hole
for (s = [-1, 1]) translate([ads_x + ads_w - ads_hole_edge, s * ads_hole_span / 2, sensor_z - e]) {
    // wide post, the board lies on it
    cylinder(d = 4, h = 2.5);
    // thin peg, goes through the hole in the board
    cylinder(d = ads_peg_d, h = 5);
}
// 2 simple posts under the opposite edge
for (s = [-1, 1]) translate([ads_x + 2.5, s * ads_hole_span / 2, sensor_z - e]) cylinder(d = 3.5, h = 2.5);
{% endhighlight %}

The sensor is more interesting - it has a shape of a rounded triangle. So I described the contour once, with an option to grow it:

{% highlight c++ %}
// grow = 0 is a default value, so the argument is optional
module sensor_2d(grow = 0) {
    // radius of the rounded corners
    r = 6.6;
    // hull wraps 3 circles into a rounded triangle
    // offset makes the whole contour bigger by "grow"
    offset(grow) hull() {
        // circle 1: the narrow end
        translate([r, 0]) circle(r);
        // circles 2 and 3: corners of the wide end
        for (s = [-1, 1]) translate([sensor_l - r, s * (sensor_w / 2 - r)]) circle(r);
    }
}
{% endhighlight %}

Now a wall around the sensor is one line: the bigger contour minus the smaller one.

{% highlight c++ %}
// bigger contour minus smaller one = a ring 0.7 mm thick
difference() { sensor_2d(fit + 0.7); sensor_2d(fit); }
{% endhighlight %}

I keep only 3 pieces of this wall - enough to hold the sensor, and there is still a place for wires and fingers. Other holes in the tray are for wires and for screw posts.

### Step 9 - Add a lid

The lid has a lot of small things: a window, snaps, screws and a place for the button.

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/lid.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/lid.png" alt="the lid, upside down" width="500"/>
</a>
</div>
<br>
<br>

**Window.** The edges are bevelled, so the screen doesn't look like it's at the bottom of a well. Again `hull`, between a smaller rectangle inside and a bigger one outside:

{% highlight c++ %}
// everything between these 2 boxes becomes solid
hull() {
    // inner side: real size of the window
    box(wx - window_l / 2, wx + window_l / 2, -window_w / 2, window_w / 2, inner_h - e, inner_h + 0.8);
    // outer side: 1.5 mm bigger in each direction, almost flat
    box(wx - window_l / 2 - 1.5, wx + window_l / 2 + 1.5, -window_w / 2 - 1.5, window_w / 2 + 1.5, inner_h + lid_t, inner_h + lid_t + e);
}
{% endhighlight %}

**Snaps.** A thin tongue goes inside the body, with a small horizontal cylinder on it. The body has a groove at the same height:

{% highlight c++ %}
// for every position from the list, on both sides of the lid
for (x = snap_x) mirror_y() {
    // the tongue: 12 mm long, 1.2 mm thick, goes down by lip_h
    box(x - 6, x + 6, inner_w / 2 - 1.35, inner_w / 2 - 0.15, inner_h - lip_h, inner_h + e);
    // the bump: rotate puts the cylinder horizontally, along X
    // $fn - number of segments in a circle, 16 is enough here
    translate([x - 4, inner_w / 2 - 0.15, inner_h - 1.5]) rotate([0, 90, 0]) cylinder(r = 0.5, h = 8, $fn = 16);
}
{% endhighlight %}

The groove has a radius of 0.65 and the cylinder 0.5, so there is a place for a "click".

**Screws.** The slim case is long, so in addition to the snaps it has 2 screws in the middle. The hole in the lid is 2.3 mm (the screw moves freely), the hole in the post is 1.7 mm (the screw cuts its own thread).

**Button.** Two rails with small hooks hold a regular 6x6 button, without glue on the electrical parts:

{% highlight c++ %}
module button_rails() {
    // cap flange + button + a small gap
    depth = 1.2 + btn_h + 0.2;
    // scale with -1 works as a mirror, so we get 2 rails
    for (s = [-1, 1]) scale([s, 1, 1]) {
        // the rail: a thin wall beside the button
        translate([btn_size / 2 + 0.15, -5.2, -e]) cube([1.4, 10.4, depth + 1.2]);
        // move the hook to the end of the rail and turn it
        translate([btn_size / 2 + 0.15, -1.5, depth]) rotate([-90, 0, 0])
            // polygon draws a triangle by 3 points
            // linear_extrude makes it 3 mm long
            linear_extrude(3) polygon([[0.1, 0.6], [-0.5, 0], [0.1, -1.1]]);
    }
}
{% endhighlight %}

There are also 2 long legs. They end 0.3 mm above the tray, so when the lid is closed, the tray has nowhere to go.

### Step 10 - Button caps

Both caps are the simplest parts here - a flange that can't fall out, and a stem that goes through the wall:

{% highlight c++ %}
module power_cap() {
    // flange: 11 x 6 x 1 mm, stays inside the case
    translate([-5.5, -3, 0]) cube([11, 6, 1]);
    // stem: goes through the wall and 0.8 mm out
    translate([-3.75, -1.75, 0]) cube([7.5, 3.5, 1 + wall + 0.8]);
}
module button_cap() {
    // flange, as wide as the button itself
    translate([-5, -btn_size / 2, 0]) cube([10, btn_size, 1]);
    // round stem: flange + lid + 1 mm outside
    cylinder(d = btn_stem_d, h = 1 + lid_t + 1);
}
{% endhighlight %}

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/caps.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/caps.png" alt="button caps" width="300"/>
</a>
</div>
<br>
<br>

Heights depend on `wall` and `lid_t`, so if u make the case thicker, the buttons are still reachable.

### Step 11 - Put everything on the screen

The last piece is a switch that decides what to draw. Remember the `part` variable from step 2?

{% highlight c++ %}
// body: move up, because its floor is below zero
if (part == "body") translate([0, 0, floor_t]) body();
// lid: rotate turns it upside down, translate puts it on the bed
else if (part == "lid") translate([0, 0, inner_h + lid_t]) rotate([180, 0, 0]) lid();
// tray: move down from its place above the battery
else if (part == "tray") translate([0, 0, -tray_z]) tray();
...
{% endhighlight %}

All parts are modelled in their real place in the case, and only here they are moved to the print bed. The lid is also flipped, so it prints without supports too.

For the exploded view, one tiny module is enough:

{% highlight c++ %}
// move children up by d, but only in the exploded view
module explode(d) { translate([0, 0, part == "exploded" ? d : 0]) children(); }
{% endhighlight %}

And if u cut the body in half, u can check that everything is in its place:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/section.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/section.png" alt="cross-section" width="500"/>
</a>
</div>
<br>
<br>

In OpenSCAD, a module definition only declares a shape; it never draws anything on its own. That `if / else if / else` chain is the top-level dispatcher that actually calls the modules based on the selected part. If you deleted it, the file would still compile with no errors, but the preview window would be completely empty.

So it serves two roles at once:

* **Switchboard**: picks which object (or debug/fit-test view) gets rendered.
* **Orientation/Layout**: applies print-bed flips (`body`, `lid`, `tray`) or `exploded` Z offsets (`exploded`) when needed.

Putting all components together:

<iframe
  src="{{ site.baseurl }}/assets/posts/images/2026-12-19-parametric-case-with-openscad/EMG Enclosure 3D Preview.html"
  title="EMG Enclosure 3D Preview"
  width="100%"
  height="760"
  style="border: 1px solid #d4d4d4; border-radius: 8px; padding: 4px;"
  loading="lazy">
</iframe>

<a href="{{ site.baseurl }}/assets/posts/images/2026-12-19-parametric-case-with-openscad/EMG Enclosure 3D Preview.html" target="_blank" rel="noopener">
  Open interactive EMG Enclosure 3D Preview
</a>


## Export and print

For one part: select it in the Customizer, press **F6** to render and **F7** to save the STL.

But we have 5 parts, so it's better to ask the terminal to do this work:

{% highlight console %}
# repeat the command for every part
for p in body lid tray power_cap button_cap fit_test; do
  # -D sets a variable, -o is the output file
  openscad -D "part=\"$p\"" -D 'variant="A"' -o "$p.stl" case.scad
done
{% endhighlight %}

`-D` overrides any variable from the file, so `-D fit=0.4` gives u a set of looser parts without any change in the code.

### Print a test first

U probably noticed `fit_test` in the list. It's a few small pieces cut from the real model: the wall with USB, the rails for the button and the hole for the jack.

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/fit_test.png">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-19-parametric-case-with-openscad/fit_test.png" alt="fit test" width="450"/>
</a>
</div>
<br>
<br>

It's done with `intersection` - the model and a box around the interesting place. For example, the jack hole:

{% highlight c++ %}
// keep only the part of the body that is inside the box:
// 26 x 20 mm of the wall around the jack
intersection() { body(); box(inner_l, inner_l + wall, -13, 13, jack_z - 10, jack_z + 10); }
{% endhighlight %}

It needs just a few grams of plastic. Print it, try the cable, the button and the jack, fix the parameters, and only then print the whole case.

### Settings for 3D printing

| Setting | Value |
|---|---|
| Material | PETG (stronger) or PLA |
| Nozzle / layer | 0.4 / 0.2 mm |
| Walls | 3 lines |
| Infill | 20 % |
| Supports | not needed |
| Brim | 3 mm, only for the caps |

> Don't use filament with metal or carbon - it can block the Wi-Fi signal.

## Putting it together

With all parts printed and electronics soldered and tested on the table, the order is next:

1. Put the button cap into the lid, then the button, legs out.
2. Put the power cap into its hole above USB, from the inside. A piece of tape outside will hold it for now.
3. Put the battery on the floor, with wires to the screen side. Add a layer of kapton tape on top.
4. Place the tray above the battery. The ADS1115 goes on 2 pegs, the sensor into its nest, with the jack looking at the round hole.
5. Put the screen with the Pico on its seats, USB to its opening, and connect the battery.
6. Hide the wires, close the lid until it clicks, and add 2 screws.

> Never press on the battery. If the lid doesn't close - look for a squeezed wire, don't use force. And check the battery polarity with a multimeter before u connect it: the colors of the wires depend on the seller.

> If your device also has electrodes, never connect USB while they are on a body. Use only the battery. This is a hobby prototype, not a medical device.

## What to change if something doesn't fit

| Problem | Parameter |
|---|---|
| Parts are too tight | `fit` + 0.1 |
| Part of the screen is hidden | `window_l`, `window_w`, `window_shift` |
| USB cable doesn't go in fully | `usb_w`, `usb_h` |
| Holes are too high or too low | `usb_depth`, `shim_btn_depth`, `jack_up` |
| Another battery | `bat_l`, `bat_w`, `bat_h` |

## Pitfalls

1. **Same planes** - always overlap shapes a bit when u merge them, and cut a bit further than needed.
2. **Connector is not a cable** - the opening should fit the plug housing, not only the socket.
3. **Assembly path** - a part can fit perfectly and still be impossible to put in. Check that it can go straight down from the top.
4. **Antenna** - keep the battery, wires and metal away from the Wi-Fi antenna. On the Pico it's on the side opposite to USB.
5. **Estimated sizes** - everything that u didn't measure will be wrong. Measure, then print the test.

## Conclusions

A case looks like a complex thing, but as usual, it can be divided into simple ones: a few boxes, a few cylinders, and `difference` between them. And when all sizes are variables, the next version of the device is not a new design, just a few new numbers.

[download full source]({% link assets/posts/images/2026-12-19-parametric-case-with-openscad/case.scad.zip %})

## Resources

* [OpenSCAD](https://openscad.org)
* [OpenSCAD cheat sheet](https://openscad.org/cheatsheet/)
* [OpenSCAD User Manual](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual)
* [Raspberry Pi Pico 2 W datasheet](https://datasheets.raspberrypi.com/picow/pico-2-w-datasheet.pdf)
* [LiPo SHIM for Pico](https://shop.pimoroni.com/products/pico-lipo-shim)
* [Pico-LCD-1.8](https://www.waveshare.com/wiki/Pico-LCD-1.8)
* [ADS1115](https://www.ti.com/product/ADS1115)
* [MyoWare 2.0 Muscle Sensor](https://myoware.com/products/muscle-sensor/)
