# Tutorial Nine: Programmed Signals (narration, longer draft v2)

Each numbered section is one thing on screen, shown in *[brackets]*. Edit the
words freely; keep the numbers and the bracketed actions. One take, a short
pause between sections. About four minutes.

The example: a photo that rocks gently from side to side, driven by a sine
wave, and grows in steps you draw yourself, with no music at all. Along the
way it covers every signal type in the Signal Editor, and ends with MIDI
triggers.

---

## 01. Welcome
*[An empty project. The pointer rests on the stage.]*

Welcome to Tutorial Nine. In Tutorial Five we made a photo react to music.
But music isn't the only thing that can drive your visuals. This time we'll
make signals of our own, and use them to animate a photo with no music at all.

## 02. What's a programmed signal?
*[The pointer rests on the stage.]*

A programmed signal is a value that changes over time in a pattern you
choose: a smooth wave, a pulse, a single swell, or a shape you draw. Any
setting that can follow the music can follow one of these instead.

## 03. A photo
*[A photo is dragged onto the timeline; it is made half size and moved to the right.]*

Let's drag a photo onto the timeline, and make it a little smaller so we can
see it move.

## 04. The Signal Editor
*[The Signal Editor button above the timeline is outlined and clicked; the editor opens.]*

Signals are made in the Signal Editor. Open it with this button above the
timeline.

## 05. Finding your way around
*[The plot, the Signal menu, the Type menu, and the add and remove buttons are outlined in turn.]*

The plot shows the selected signal over time. This menu chooses which signal
you're editing, this one sets its type, and these buttons add a new signal or
remove the selected one. You can also zoom in on the plot.

## 06. The Sine Example
*[Sine Example is selected; the plot shows a smooth wave.]*

Every project starts with a Sine Example: a smooth wave that rises and falls.

## 07. Gain, frequency and offset
*[Gain is lowered, then raised; Freq is raised, then lowered; Offset is moved. The plot changes with each.]*

Gain sets how big the wave is. Frequency sets how fast it repeats. And
offset slides the whole wave up or down. Watch the plot change as I move
each one.

## 08. Other wave shapes
*[The Type menu is set to Square, then Triangle, then Sawtooth, then back to Sine; the plot changes each time.]*

The type changes the wave's shape. Square jumps between high and low, like a
switch. Triangle rises and falls in straight lines. Sawtooth rises slowly and
drops at once. We'll keep the sine for our photo.

## 09. Decay
*[Decay is raised; the plot shows the wave dying away over time.]*

Decay makes the wave fade away over time, like a bell ringing out. I'll set
it back to zero, so ours keeps going.

## 10. A new signal: ADSR
*[The add button is clicked; a new signal appears. Its type is set to ADSR; the plot shows a single rise and fall.]*

Let's add a new signal with the plus button, and set its type to ADSR. That
stands for attack, decay, sustain and release: a single swell that rises,
settles, holds and then fades, like a note played on a keyboard.

## 11. Shaping the envelope
*[Attack, Decay, Sustain and Release are each changed; Lifetime is outlined; Curve is set to Exp.]*

Attack sets how quickly it rises, decay how quickly it settles, sustain the
level it holds, and release how slowly it fades. Lifetime is how long it
lasts, and the curve can be straight or exponential. Envelopes like this are
perfect for triggers, which we'll come to at the end.

## 12. Drawing your own: Manual Input
*[Another signal is added; its type is set to Manual Input. Points are clicked onto the plot, making rising steps.]*

Now let's draw one. Add another signal and set its type to Manual Input. Then
click on the plot to place points, and the signal joins them up. I'll draw
three steps that climb.

## 13. Editing points
*[A point is dragged; Extent is outlined; Remove Points and Clear All Points are outlined.]*

Drag a point to move it. Extent sets how long the drawing lasts. Remove
Points takes points away, and Clear All Points starts again.

## 14. Custom signals
*[The Type menu is set to Custom; Select Channel and Channel Name are outlined. The type is set back to Manual Input.]*

Custom signals are imported from elsewhere, and can have several channels,
each with its own name. For example, the coordinates of something moving over
time, with one channel for x and one for y. We'll stay with our drawing.

## 15. Rotation follows the sine
*[The Signal Editor is moved aside. The mode button beside Rot is clicked once; it turns blue.]*

Now let's connect them to the photo. Click the mode button beside rotation
once. Blue means it follows a signal.

## 16. Choosing the signal
*[Sine Example is chosen in the rotation's signal menu; enable is ticked.]*

In its signal menu, choose Sine Example, and tick enable.

## 17. A gentle rock
*[The rotation's modulation range is set to 40.]*

The modulation range sets how far the signal can turn it. Forty degrees
gives a gentle rock rather than a full spin.

## 18. Width follows the drawing
*[The mode button beside Wid is clicked once; the drawn signal is chosen; enable is ticked.]*

Let's do the same for width, but this time choose the signal we drew.

## 19. Press play
*[Play is pressed; the photo rocks from side to side and grows in steps.]*

Press play. The photo rocks with the sine wave, and grows in the steps we
drew. Two settings, two signals, and no music at all.

## 20. Changing it while it plays
*[The sine's frequency is changed while playing; the rocking speeds up. The rotation's gain is lowered.]*

You can change a signal while it plays. Raise the frequency and it rocks
faster. Or lower the gain beside rotation for a smaller sway.

## 21. Pausing
*[Play is pressed again; playback stops.]*

Let's pause there.

## 22. MIDI
*[The MIDI button is outlined.]*

If you have a MIDI keyboard or controller, connect it here.

## 23. Triggers
*[The mode button beside Alpha is clicked twice; it turns orange. Its MIDI menu, Channel and Note Number are outlined.]*

Click a mode button twice and it turns orange: a trigger. Each time a MIDI
note is struck, it plays a signal. Because notes are separate events, an
envelope like our ADSR suits a trigger best, but it can also start a
continuous signal like a sine. Choose whether it listens to notes or
controllers, which channel, and which note. So a photo can flash on every
note you play.

## 24. Mixing signals and music
*[The photo on the stage.]*

And you can mix all of this. Size could follow the bass of a song, while the
rotation follows a slow sine, and a MIDI pad makes it flash.

## 25. Wrap-up
*[The photo on the stage. Fade out.]*

That's programmed signals. Try a square wave to make something blink, or
draw a signal that matches the shape of your song. Next time: rendering your
video.
