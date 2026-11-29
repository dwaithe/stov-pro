# Tutorial Eight: Build Shapes (narration, longer draft v2)

Each numbered section is one thing on screen, shown in *[brackets]*. Edit the
words freely; keep the numbers and the bracketed actions. One take, a short
pause between sections. About four and a half minutes.

Lines marked **[CHECK]** describe a control whose exact behaviour I couldn't
confirm from the app's code. Please try it before recording, then reword or
cut the line.

The example: a small planet. A circle with a glowing gradient, a ring around
it made from an arc, a border, a crater cut out of it, and a few stars made
from a polygon. Along the way it covers every part of the Build tab.

---

## 01. Welcome
*[An empty project. The pointer rests on the stage.]*

Welcome to Tutorial Eight. So far we've used ready-made assets. This time
we'll build our own graphic from shapes: a little planet with a ring and some
stars, and along the way we'll look at everything in the Build tab.

## 02. An empty graphic
*[The Empty Graphic in the shapes row is outlined, then dragged onto the stage.]*

Every shape graphic starts from the Empty Graphic, here in the shapes row. It's
a blank canvas. Drag it onto the stage.

## 03. The Build tab
*[The Build tab at the top of the properties panel is clicked.]*

With it selected, open the Build tab at the top of the properties panel. This
is where all the shape tools live.

## 04. The graphic's own stage
*[Graphic Stage Width and Height are outlined.]*

At the top is the size of the graphic's own canvas, its width and height.
Shapes are drawn inside it, and the whole graphic can then be moved and sized
on the main stage like any other asset.

## 05. The shape buttons
*[The top row of shape buttons is outlined, then the row below.]*

Next are the shape buttons. The top row adds filled shapes: a triangle, a
rectangle, a circle, a right-angled triangle, an arc, a polygon, a curve, and
pixel art. The row below adds the same shapes as outlines.

## 06. A circle
*[The circle button is clicked; a circle appears on the stage.]*

Let's start our planet with a circle.

## 07. Moving and resizing
*[The circle is dragged on the stage, then resized from a corner handle. Its X, Y, Width and Height are outlined.]*

Drag a shape to move it, and drag its handles to resize it. Or type exact
values here: its position and its size.

## 08. Making it bigger
*[Width and Height are both set to 300.]*

I'll make it a bit bigger, three hundred by three hundred.

## 09. Colour and gradients
*[Fill Type is set to Radial; the two colours are changed to yellow and deep orange.]*

Now the fill. Solid is a single colour, but let's choose radial, which blends
from one colour in the middle to another at the edge. I'll pick a bright
yellow and a deep orange.

## 10. Moving the light
*[Centre X and Y of the gradient are changed; the bright spot moves up and to the left.]*

The centre sets where the blend starts. Moving it up and to the left makes the
planet look lit from one side.

## 11. Linear gradients and end alpha
*[The pointer moves over Angle and End Alpha.]*

A linear gradient blends in a straight line instead, and its angle turns the
direction. End alpha lets the second colour fade to transparent.

## 12. A border
*[Border Enabled is switched on; Border Width is set to 6 and its colour to white.]*

Every shape can have a border. Switch it on, then set its width, colour and
transparency.

## 13. An arc for the ring
*[The arc button is clicked; an arc appears.]*

Now for the ring. Click the arc button.

## 14. Shaping the arc
*[Angle Start is set to 0 and End to 360; Inner Radius Factor is raised; the arc becomes a ring.]*

An arc has a start and an end angle. From zero to three hundred and sixty, it
goes all the way round. The inner radius factor cuts out the middle, turning
it into a ring.

## 15. Squashing and tilting it
*[The ring's Width is set to 460 and Height to 120, then Rotation to -15. It is moved over the planet.]*

Make it wide and flat, tilt it with the rotation, and move it over the planet.

## 16. Ordering shapes
*[The Order buttons are outlined; Send Backward is clicked and the ring goes behind the planet.]*

Shapes are stacked in the order you add them. These buttons bring the selected
shape to the front, forward one step, back one step, or right to the back. Let's
send the ring behind the planet.

## 17. Selecting shapes
*[The Select menu is opened and the planet chosen; the cross is outlined.]*

When shapes overlap, use the Select menu to pick one. The cross beside it
deletes the selected shape.

## 18. Cut-out mode
*[Graphic Mode is switched to Cut-Out; a small circle is added and placed on the planet, leaving a hole.]*

**[CHECK]** Here's something useful. Switch the graphic mode to cut-out, and
new shapes cut holes instead of adding. I'll add a small circle to make a
crater. Then switch back to add.

## 19. A polygon star
*[Graphic Mode back to Add. The polygon button is clicked; a polygon appears beside the planet.]*

Now some stars. Click the polygon button.

## 20. Editing its points
*[The point arrows step through the points; one point's X and Y are changed; a point is added.]*

A polygon is made of points. Step through them with these arrows, change a
point's position, and add or remove points with plus and minus. Snap to grid
keeps the points neat.

## 21. Rounded corners
*[Rounded Corners is switched on and its radius raised.]*

Rounded corners soften sharp edges, on rectangles and polygons.

## 22. Copy and paste
*[The star is copied and pasted twice; the copies are moved to new places.]*

To make more stars, copy and paste, then move the copies.

## 23. Curves
*[The curve button is outlined; the Curve type menu shows Straight, Smooth, Quadratic and Cubic.]*

The curve button draws a shape through points too, but its sides can bend.
Choose straight, smooth, quadratic or cubic, close it into a loop, and use
tension to tighten or loosen the bends.

## 24. Pixel art
*[The pixel art button is outlined; Edit Pixels is outlined.]*

**[CHECK]** And pixel art adds a grid you can paint square by square. Choose
the pixel size, and click Edit Pixels to open the painter, which has
ready-made sprites to start from.

## 25. Exporting
*[Export Asset: To Reactive Editor, To .png and Store as Example are outlined.]*

When you're happy with it, you can send the graphic to the Reactive Editor to
connect its shapes to sound, save it as a PNG image, or store it as an example
to use again.

## 26. Wrap-up
*[The finished planet on the stage. Fade out.]*

That's building shapes. Try making your own badge, logo or character, and
connect it to music in the Reactive Editor. Next time: programmed signals.
