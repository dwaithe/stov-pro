# Tutorial Twelve: Masks (narration, draft 1)

Each numbered section is one thing on screen, shown in *[brackets]*. Edit the
words freely; keep the numbers and the bracketed actions. One take, a short
pause between sections. About three and a half minutes.

Filmed in SToV-Pro with the pyramid photo from Tutorial Eleven, unless you'd
like another picture.

## The rules this script teaches (checked in the code)

| Rule | What the app does |
|---|---|
| A clip has one mask at most | The Mask menu picks a single clip, or none. |
| One mask can serve many clips | Each clip that picks it is masked by it. |
| A mask can't have a mask of its own | Once a clip is used as a mask, its Mask menu is replaced by "Mask to:", naming the clip it masks. So two clips can't mask each other. |
| Masks work only where the clips overlap in time | While the mask's clip isn't playing, the masked clip shows in full. While the masked clip isn't playing, a shape mask is drawn as an ordinary shape. |
| Deleting a mask releases the clip it masked | Its Mask goes back to none and the clip shows in full. |
| What can be a mask | Shapes and graphs, photos, videos and text. Pixel art masks with its coloured pixels only. |

---

## 01. Welcome
*[The pyramid photo full on the stage. The pointer rests on it.]*

Welcome to Tutorial Twelve. This one is all about masks. A mask lets a
picture show only through a shape, like looking through a window. We'll make
one, then look at the rules that decide when a mask works and when it
doesn't.

## 02. Photo and circle
*[A Circle is dragged from the simple primitives onto the stage, over the photo.]*

Here's the photo on the stage. Now drag a circle on top of it. This circle
will be our window.

## 03. A nickname
*[The circle is selected; in the Asset tab its nickname is set to "window".]*

First, give the circle a nickname, "window". The Mask menu lists every clip
by name, and without a nickname you'd be hunting for a string of random
letters.

## 04. Setting the mask
*[The photo is selected; in the Asset tab, Mask is set to "window". The circle disappears and the photo shows only through it.]*

Select the photo, and in the Asset tab, set Mask to "window". The circle
vanishes, and the photo shows only through it. The mask itself isn't drawn
any more: it just decides where the picture can be seen.

## 05. Moving the window
*[The circle is selected on the timeline and dragged across the stage; a different part of the photo shows through it. Then it's made bigger.]*

The circle is still there, so select it from its clip on the timeline. Move
it, and the window moves across the photo while the photo stays put. Make it
bigger, and you see more.

## 06. One mask per clip
*[The photo is selected again; the Mask menu is opened, showing its single choice.]*

Each clip can have only one mask. The Mask menu holds a single choice, so
picking another clip here replaces "window". To show a picture through two
shapes at once, build them into one asset in the Build tab and use that as
the mask.

## 07. One mask, many clips
*[A video is added to the stage and its Mask set to "window" too; both the photo and the video now show through the circle.]*

A mask can be shared, though. Here's a video, and I'll set its mask to
"window" as well. Now the photo and the video both show through the same
circle, layered just as they are on the timeline.

## 08. No masking each other
*[The circle is selected; in the Asset tab its Mask menu has been replaced by "Mask to:" and a clip's name.]*

Now select the circle. Where the Mask menu was, it says "Mask to", and the
name of the clip it's masking. A clip that's being used as a mask can't have
a mask of its own. That stops two clips masking each other, which would
leave nothing to see.

## 09. Masks and time
*[On the timeline the circle's clip is shortened so it ends halfway through the photo's clip. Play is pressed.]*

Masks also depend on time. A mask only works while both clips are playing.
I'll shorten the circle's clip so it ends halfway through the photo. Press
play. While they overlap, the photo shows through the window. As soon as the
circle's clip ends, the photo shows in full again.

## 10. And the other way round
*[The circle's clip is moved so it starts before the photo's clip; the play point is set before the photo starts. The circle is drawn as a plain circle until the photo begins.]*

It works the other way too. If the circle's clip starts before the photo,
there's nothing for it to mask yet, so you just see a plain circle. The
moment the photo starts, the circle turns back into a window. So line the
clips up on the timeline wherever you want the mask to work.

## 11. Removing a mask
*[The photo's Mask is set back to "none"; the photo shows in full and the circle is drawn again.]*

To remove a mask, set Mask back to none. The photo shows in full and the
circle is drawn again as an ordinary shape. Deleting the circle does the
same: its clips go back to showing in full.

## 12. What makes a good mask
*[In turn: a ring from the Build tab, the Pixel Art heart, a word of text, each masking the photo.]*

Almost anything can be a mask: a ring built in the Build tab, the Pixel Art
heart, a word of text, even another photo or video. Pixel art masks with its
coloured pixels only, so the heart gives you a heart-shaped window.

## 13. Making it move
*[The circle's Width and Height are both connected to the music; play is pressed and the window pulses with the beat.]*

And because a mask is just another clip, you can make it react. Connect the
circle's width and height to the music, both of them so it stays round, and
the window breathes with the beat.

## 14. Wrap-up
*[The pulsing window over the photo, full screen. Fade out.]*

So: one mask per clip, one mask shared by as many clips as you like, no
masking each other, and masks only where the clips overlap in time. Try the
interactive Masks tutorial from the Help menu to practise. Thanks for
watching.
