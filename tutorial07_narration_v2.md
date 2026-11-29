# Tutorial Seven: Keyframes (narration, longer draft v2)

Each numbered section is one thing on screen, shown in *[brackets]*. Edit the
words freely; keep the numbers and the bracketed actions. One take, a short
pause between sections. About three and a half minutes.

Lines marked **[CHECK]** describe a control I couldn't confirm from the app's
code or the earlier film. Please check what it does before recording, then
reword or cut the line.

The example: a photo starts small in the top-left corner, grows as it moves to
the centre, then turns and fades out. That's three keyframes, and it shows
position, size, rotation and transparency.

---

## 01. Welcome
*[An empty project. The pointer rests on the stage.]*

Welcome to Tutorial Seven. In this one we'll bring a photo to life with
keyframes: we'll move it, grow it, turn it and fade it out, all without any
music.

## 02. What's a keyframe?
*[The pointer rests on the stage.]*

A keyframe is a snapshot of a clip at one moment in time. It records where the
clip is, how big it is, how far it's turned, and how see-through it is. You
set the important moments, and Sound to Vision fills in everything in between,
so the clip moves smoothly from one keyframe to the next.

## 03. A photo
*[A photo is dragged onto the timeline; it fills the stage.]*

Let's drag a photo onto the timeline. It fills the stage to begin with.

## 04. The first keyframe is already there
*[The Asset Keyframes section is outlined. It shows 0 seconds.]*

Every clip starts with one keyframe, at its very beginning. You can see it
here in the Asset Keyframes section, at zero seconds. With the play point at
the start, anything we change is saved in that first keyframe.

## 05. Setting the start
*[Wid is set to 640 and Hei to 360; the photo shrinks into the top-left corner.]*

So let's set how the photo begins. I'll make it small: a width of six hundred
and forty, and a height of three hundred and sixty. X and Y are both zero, so
it sits in the top-left corner.

## 06. Moving the play point
*[The time axis is double-clicked at about four seconds; the play point moves there.]*

Now we choose the next moment. Double-click on the time axis at about four
seconds to move the play point there.

## 07. Adding a keyframe
*[The keyframe button in the timeline toolbar is outlined and clicked; a new mark appears on the clip.]*

Click the keyframe button in the timeline toolbar. A new keyframe is added
at the play point, and you can see its mark on the clip.

## 08. Changing it
*[X is set to 320, Y to 180, Wid to 1280 and Hei to 720; the photo grows into the centre.]*

Anything we change now is saved in this new keyframe. I'll make it bigger, a
width of twelve eighty and a height of seven twenty, and move it to the centre:
X three hundred and twenty, Y one hundred and eighty.

## 09. Playing it back
*[Back to the start; play is pressed; the photo grows as it glides to the centre. Play is pressed again to stop.]*

Go back to the start and press play. Over four seconds the photo moves and
grows at the same time, because both changed between the two keyframes.

## 10. A third keyframe
*[The play point is moved to about eight seconds; the keyframe button is clicked; a third mark appears.]*

You can add as many keyframes as you like. Let's move the play point to eight
seconds and add a third.

## 11. Turning and fading
*[Rot is set to 360 and Alpha to 0.]*

This time we'll leave its position and size alone, set the rotation to three
hundred and sixty, a full turn, and set alpha to zero, so it fades out
completely.

## 12. Playing all three
*[Back to the start; play; the photo glides and grows, then spins and fades. Stop.]*

Play it from the start. It glides in and grows, then spins round and
disappears. Three keyframes, and a small animation.

## 13. How it moves between keyframes
*[The interpolation menu beside X is opened, showing linear, ease, bounce and others.]*

Each setting has a menu beside it that decides how it travels from one
keyframe to the next. Linear moves at an even speed. The others ease in
gently, ease out to a soft stop, bounce, or overshoot and settle back.

## 14. Trying a bounce
*[A bounce option is chosen for X and for Y; play from the start; the photo bounces into place. Stop.]*

Let's choose a bounce for X and Y, and play it again. Now it bounces into
place instead of sliding.

## 15. One menu per setting
*[The pointer moves down the menus beside Y, Wid, Hei, Rot and Alpha.]*

Every setting has its own menu: position, size, rotation and alpha. So the
photo can slide in smoothly while its size bounces, or turn steadily while it
fades with an ease.

## 16. Stepping between keyframes
*[The previous and next arrows in Asset Keyframes are clicked; the time box changes; the settings show each keyframe's values.]*

Use these arrows to step between a clip's keyframes. The box shows the time of
the selected keyframe, and the settings show its values, ready to change.

## 17. Changing a keyframe later
*[The first keyframe is selected; Wid and Hei are changed; play shows the new start.]*

To change a keyframe later, step to it and edit the settings. Here I'll make
the photo start even smaller.

## 18. Back to the play point, and removing one
*[The button beside the arrows is clicked; the play point jumps to the selected keyframe. The X button is outlined.]*

This button moves the play point to the selected keyframe, so you can see the
stage at exactly that moment. And this cross removes the selected keyframe, if
you don't want it any more.

## 19. Edit All Keyframes
*[The Edit All Keyframes switch is outlined.]*

**[CHECK]** This switch, Edit All Keyframes, applies a change to every
keyframe at once. It's handy if you've built an animation and decide the whole
thing should sit further to the right. Leave it off when you want each
keyframe to keep its own settings.

## 20. Intermediate keyframes
*[The Create Intermediate Keyframes row is outlined.]*

**[CHECK]** Create Intermediate Keyframes adds extra keyframes between the
selected keyframe and the one before it, evenly spaced, so you can fine-tune
the path in between.

## 21. Wrap-up
*[The animation plays once more. Fade out.]*

That's keyframes. Set the important moments, choose how it moves between
them, and Sound to Vision does the rest. Try it on a shape or some text.
Next time: building your own shapes.
