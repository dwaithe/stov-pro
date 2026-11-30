# Tutorial Thirteen: Loops (narration, draft 1)

Each numbered section is one thing on screen, shown in *[brackets]*. Edit the
words freely; keep the numbers and the bracketed actions. One take, a short
pause between sections. About five minutes.

Filmed in SToV-Pro with four photos, each 8 seconds long, placed one after
another: 0–8 s, 8–16 s, 16–24 s and 24–32 s. Each photo gets a 4-second loop
centred on it: 2–6 s, 10–14 s, 18–22 s and 26–30 s.

A still photo looks the same every time it repeats, so the loop is shown by the
play head jumping back and by the counter. If you'd like the repeat to show in
the picture too, give each photo a slow zoom (a keyframe on its Width and
Height) before filming.

## How loops behave (checked in the code)

| Feature | What the app does |
|---|---|
| Opening the editor | The Loop Editor button in the timeline toolbar is an infinity sign in a box. It sits just left of the time box. The plain infinity sign after Play is a different button: it loops the whole timeline. |
| Adding a loop | Add Loop covers the region selected on the timeline. If nothing is selected it says "Select a region on the timeline first". |
| Defaults | A new loop has a count of 5. |
| Times | Start and End can be typed (hh:mm:ss.mmm). If a time can't be read, or the End would come before the Start, the old time is put back. |
| Count and Current | When play reaches the loop's end, it jumps back to the loop's start and Current goes down by one. At 0 the loop plays straight on. So a count of 2 shows the region three times. A count of -1 loops for ever. |
| Changing Count | Current isn't changed until the loop is reset. This includes -1: a loop set to -1 doesn't repeat for ever until it's reset. |
| Live only | Loops act only during live playback, in the editor and on stage. A rendered video plays the timeline straight through once, with no loops. |
| Reset | The arrow on a row resets that loop: Current goes back to Count. Reset All does every loop. Counts are not reset when the timeline goes round again. |
| Highlight | Hovering over a loop's number turns its band on the timeline pink. |
| Go | Moves the play head to the loop's start. A MIDI note or program change does the same. |
| MIDI Note and MIDI PC | Each loop can have a note (0–127) and a program change (0–127). The L button learns them: it turns yellow, and the next note or program change you send fills it in. |

---

## 01. Welcome
*[The four photos on the timeline, the first one on the stage.]*

Welcome to Tutorial Thirteen. This one is about loops. A loop repeats part of
the timeline. You can set how many times it repeats, or jump to it whenever
you like: with a button, with a key on a MIDI keyboard, or with a foot pedal.
Loops are made for live performance. They work while you play the show, but
not in a rendered video. More on that at the end. Here I have four photos,
eight seconds each, one after another.

## 02. The Loop Editor
*[The pointer moves to the Loop Editor button (an infinity sign in a box), just left of the time box. It's clicked and the Loop Editor panel opens. The panel is dragged by its title bar to sit below the stage.]*

Open the Loop Editor with this button: an infinity sign in a box, next to the
time. Don't mix it up with the plain infinity sign after the Play button.
That one loops the whole timeline. You can drag the panel anywhere by its
title bar, so I'll move it out of the way.

## 03. Selecting a region
*[On the timeline, a region is dragged across the middle of the first photo's clip. Add Loop is clicked, and a green band appears over that region. A row appears in the table.]*

To make a loop, first select a region on the timeline. Drag across the middle
of the first photo. Then click Add Loop. A green band marks the loop on the
timeline, and a row appears in the table. If you forget to select a region,
the panel tells you to.

## 04. Exact times
*[In the row, Start is typed as 00:00:02.000 and End as 00:00:06.000. The green band moves to match.]*

Dragging is quick but rough. For exact times, type them into Start and End.
I want this loop centred on the photo: two seconds in, to six seconds. The
band on the timeline moves to match.

## 05. A loop for each photo
*[Three more loops are added the same way: 10–14 s, 18–22 s and 26–30 s. Then the pointer hovers over each row's number in turn, and that loop's band turns pink.]*

Now the same for the other three photos: ten to fourteen, eighteen to
twenty-two, and twenty-six to thirty. Each one is centred on its photo. Hover
over a loop's number to see which band is which: it turns pink.

## 06. The loop counter
*[The play point is set to the start. Play is pressed. When the play head reaches 6 s it jumps back to 2 s, and Current for loop 1 goes 5, 4, 3...]*

Press play. When the play head reaches the end of the first loop, it jumps
back to the start. Look at the Count column. Count is how many times the loop
repeats, and the number beside it shows how many repeats are left. Every
loop starts with a count of five.

## 07. Setting the count
*[Playback is stopped. Loop 1's Count is set to 2, loop 2's to 0, and loop 4's to -1.]*

Let's change them. Set the first loop to two, which gives three times through
the region in all: once, then two repeats. Zero means don't repeat at all, so
the second photo just plays through. And minus one means repeat for ever.
I'll give the last photo minus one, so the show holds on it until I say so.

## 08. Reset
*[The counters beside the new counts still show the old values. Loop 4's Count says -1 but its counter still says 5. The arrow on loop 1's row is clicked and its counter shows 2. Then Reset All is clicked: every counter matches its Count, and loop 4's shows -1.]*

Now look closely. The counters didn't change when I changed the counts. The
last loop says minus one, but its counter still says five. As it is, it
would repeat five times and then play on. A new count only takes effect
when you reset the loop. This matters most for minus one. If you forget to
reset, your for-ever loop won't be for ever. The arrow on a row resets that
loop, and Reset All, at the top, resets every loop at once. So after
changing a count, always reset.

## 09. Why reset matters
*[Play from the start. Loop 1 repeats twice, loop 2 plays straight through, loop 3 repeats, and loop 4 keeps repeating. Its counter shows -1.]*

Press play from the start. The first photo repeats twice, the second plays
straight through, and the third repeats until its count runs out. The last
one goes round and round. A loop that has used up its count stays used up.
Even if the timeline starts again, it plays straight through. So before each
run-through or performance, press Reset All.

## 10. Jumping with the buttons
*[While playing, the Go button (a play triangle) on loop 2's row is clicked; the play head jumps to 10 s. Then loop 3's Go, then loop 1's.]*

You don't have to wait for the timeline to get there. Each loop has a Go
button. Click it and the play head jumps straight to that loop's start, while
it's playing. Second photo, third, back to the first. With the counts at
minus one, each photo waits there until you jump somewhere else. Your loops
become scenes you can move between live.

## 11. MIDI on
*[The pointer moves to the MIDI controls in the top bar, and MIDI is switched on. A MIDI keyboard is shown, or named on screen.]*

The Go buttons are fine with a mouse, but on stage you'll want a controller.
Plug in your MIDI keyboard or pedal, and switch MIDI on in the top bar.

## 12. A MIDI note
*[In loop 1's row, the L button beside MIDI Note is clicked. It turns yellow. A key is pressed on the keyboard and the note number fills in. This is repeated for loops 2 to 4 on the next keys. Then, while playing, the four keys are pressed in turn and the play head jumps to each loop.]*

Each loop can be triggered by a MIDI note. Click the L, for learn, beside
MIDI Note. It turns yellow while it waits. Press a key, and its note number
fills in. You can also pick the number from the list. Give each loop its own
key. Now press play, and the keys jump between the photos, just like the Go
buttons.

## 13. A program change
*[In loop 1's row, the L beside MIDI PC is clicked and a program change is sent from the controller (a pedal or a program button). The number fills in. While playing, the program changes are sent and the play head jumps.]*

The last column is MIDI PC, for program change. Many foot pedals and
controllers send these instead of notes, one number per button. Learn it the
same way: click L, press the pedal, and the number fills in. Now you can
change scenes with your feet and keep your hands on your instrument. A loop
can have a note and a program change at the same time, and either one works.

## 14. Loops are for live
*[The Render or Export window is opened, or named on screen. Then back to the live show.]*

One important thing. Loops are for live performance. They work while the
show is playing, in the editor or on stage, where you or the music decide
what happens next. They aren't rendered. When you render a video, the
timeline plays straight through once, with no repeats and no jumps. If you
want a section to repeat in a rendered video, copy its clips along the
timeline instead.

## 15. Wrap-up
*[The four photos playing, jumping between scenes with the controller. Fade out.]*

So: select a region, add a loop, and type exact times if you need them. Count
sets how many times it repeats. Zero plays through, and minus one repeats for
ever. After changing a count, reset it, or the change won't take effect.
Go, a MIDI note or a program change will jump to any loop whenever you like.
And remember, loops are for live shows, not rendered videos. Thanks for
watching.
