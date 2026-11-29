# Circular Mirrors (narration, draft 1)

Each numbered section is one thing on screen, shown in *[brackets]*. Edit the
words freely; keep the numbers and the bracketed actions. One take, a short
pause between sections. About three minutes.

Section 00 is yours: introduce the video however you like, live. I'll keep the
finished look on screen while you talk.

---

## How this project is built (taken from traincircularmirrors.stov)

| Layer (bottom to top) | What it is | Position, size | Mask | Rotation |
|---|---|---|---|---|
| 1 | The train video, the backdrop | X 0, Y 0, 540 × 960 (fills the stage) | none | still |
| 2 | The same video again | X −58, Y 103, 540 × 960 | circle "1", a ring | Sine Example, range 180, gain 1 |
| 3 | The same video a third time | X −156, Y 133, 540 × 960 | circle "2", a disc | Sine Example, range 180, gain 0.5 |
| 4 | Circle "1": a 440 px circle with a 200 px circle cut out (Build tab) | X −20, Y 339, 440 × 440 | (is a mask) | — |
| 5 | Circle "2": a 200 px circle | X 100, Y 459, 200 × 200 | (is a mask) | — |

Both circles share one centre (200, 559), so the disc fills the ring's hole exactly. The stage is
portrait, 540 × 960 (New, Instagram 9:16), black. The video is IMG_3388.MOV (10.6 s).

The method, in five moves: **one video, three copies, two shapes, two masks, two speeds.**

---

## 00. Your introduction
*[The finished piece plays full screen: the train behind, a turning ring, and a disc turning more slowly in its middle.]*

(Your words, live.)

## 01. What we'll make
*[The finished piece keeps playing. The ring and the disc are outlined in turn.]*

Here's how it works. It's one video, used three times. The first copy is the
background. The other two are each seen through a circle, a ring and a disc,
and each one turns, so the circles look like mirrors.

## 02. A portrait stage
*[New is opened and the Instagram 9:16 stage chosen; the stage turns portrait.]*

Start with a portrait stage: open New, and choose Instagram, nine by sixteen.

## 03. The video
*[Import Media Files is chosen in the Media menu; the train video appears in the imported row.]*

Import your video from the Media menu. It appears in your imported files.

## 04. The background copy
*[The video is dragged onto the stage; X, Y, width and height are set to 0, 0, 540 and 960.]*

Drag it onto the stage, then make it fill the stage: X and Y zero, width
540, height 960. This first copy is the background.

## 05. Two more copies
*[The video is dragged onto the stage twice more; each new copy is moved with X and Y.]*

Now drag the same video on twice more. Move each new copy a little, so it
shows a different part of the picture. Right now they just sit on top of each
other; the circles will change that.

## 06. A disc
*[A Circle is dragged from the simple primitives onto the stage, set to 200 by 200, and given the nickname 2.]*

Next, the shapes. Drag a circle onto the stage and make it 200 by 200. Give it
a nickname, 2, so it's easy to find in a moment.

## 07. A ring
*[A second circle is added, made 440 by 440 and nicknamed 1. In the Build tab a smaller circle is added in its middle, and Cut-out is switched on: it becomes a ring.]*

Add a second, bigger circle, 440 by 440, and nickname it 1. To turn it into a
ring, open the Build tab, add a smaller circle in its middle, and switch on
cut-out. That punches a hole through it.

## 08. Lining them up
*[The ring and the disc are moved so they share a centre; the disc sits in the ring's hole.]*

Line the two up so they share the same centre. The disc fills the hole in the
ring exactly.

## 09. The first mask
*[The second video copy is selected; in the Asset tab, Mask is set to 1. The ring now shows that copy of the video.]*

Now the magic. Select the second copy of the video, and in the Asset tab set
Mask to 1, the ring. The copy is now only seen through the ring, and the ring
itself disappears: it's become a window.

## 10. The second mask
*[The third video copy is selected; Mask is set to 2. The disc now shows that copy.]*

Select the third copy and set its mask to 2, the disc. Now we have a ring and
a disc, each showing a different part of the same video.

## 11. Making them turn
*[The second copy's Rotation is set to follow a programmed signal: Sine Example, range 180.]*

To make them turn, select the second copy, set Rotation to follow a signal,
and choose Sine Example, with a range of 180. It now swings slowly back and
forth.

## 12. Two speeds
*[The third copy is given the same signal, with the gain set to half.]*

Give the third copy the same sine, but set its gain to a half. It turns only
half as far, so the disc and the ring move against each other.

## 13. Press play
*[Play is pressed; the ring and disc turn over the train.]*

Press play. One video, three copies, two circles: circular mirrors.

## 14. Wrap-up
*[The finished piece full screen. Fade out.]*

Try it with your own footage: more rings, different shapes, or let the music
drive the rotation instead of a sine. Thanks for watching.
