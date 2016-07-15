This is the wiki page for the 16-color palette, 16x16 pixel tile/sprite game and music editor being developed at [this github repository](https://github.com/lowagner/bitbox-modes#palette16tile).

Development can be read up on at the [Pyra forums](https://pyra-handheld.com/boards/threads/integrated-game-music-sprite-editor-for-the-bitbox.77607), and some older stuff [here](https://groups.google.com/forum/#!topic/bitbox-console/PydirhIrXyE).

## User Manual

Hit select to change the mode, and other buttons are mostly well documented.

![Flow chart](https://raw.githubusercontent.com/lowagner/bitbox-modes/master/palette16tile/Navigation.png)

### Instrument Editor

An instrument is made up of 16 or fewer instrument commands, which specify which sounds to play and when.  It takes some getting used to, but the commands are very powerful.

When editing an instrument, and it doesn't make any sound, make sure to add a *note*.  The melodic waveforms (sine wave, triangle, saw, or square wave) require a note to sound.  (Also ensure a nonzero volume, but each time a note is hit the instrument volume is set to some default.)  For the noise waveforms (white noise, red noise, violet noise), a note is not required; the noise will begin when the noise waveform is encountered in the instrument command list.

Also make sure to add some wait commands (e.g. `W4`) when changing waveforms or volumes or anything really.  The instrument commands are all parsed simultaneously unless there is a wait.  

#### Instrument Commands

| name | values | description |
|------|--------|-----------------------|
| break |  `00`  | ends the instrument commands early |
| side | `sh, L_, _R, LR` | puts audio output into left/right channels (or none, shh) |
| waveform | `∿, ∧∨, //, ..., #-, ...` | sine, triangle, saw, square, and various noise waveforms |
| volume | `VX`, with `X=0-f` | sets instrument volume |
| note | `C, C#, ..., Bb, B, C, ... Eb` | plays a note, second partial octave is shaded funny |
| wait | `WX`, with `X=1-G` | pauses command evaluation for `X` frames (still plays notes if applicable) |
| fade in | `<X`, with `X=0-f` | sets change-in-volume-over-time to `+X` units |
| fade out | `>X`, with `X=0-f` | sets change-in-volume-over-time to `-X` units |
| vibrato | `~X`, with `X=0-f` | smaller two bits of `X` (0,1,2,3) correspond to vibrato amplitude, second two bits (0,4,8,c) correspond to vibrato rate |
| bend | `╯X`, with `X=0-7`, or `╮X` with `X=1-8` | frequency bends up `╯` or down `╮`, faster with increasing `X`. |
| note inertia | `iX`, with `X=0-f` | the bigger `X` is, the more the instrument will slide between notes |
| bitcrush | `◣X`, with `X=0-f` | crunches the sound a bit.  only values `X<=7` make sense. |
| duty | `ΓX`, with `X=0-f` | sets the point at which pulse wave transitions from min to max (`X=8` is a square wave) |
| duty delta | `ΔX`, with `X=0-f` | sets the change-in-duty-over-time to X units |
| randomize | `RX`, with `X=0-f` | randomizes the parameter of the command at location `X` |
| jump | `JX`, with `X=0-f` | jump to track command `X`.  make sure there's a wait (e.g. `W4`) between `X` and the jump point (if `X` is earlier) |


#### Example Instruments

The first instrument sounds eerie and ghostly:

| position | command | description |
|-----|---------|-------------|
|  0:  |   `C`     | play a C note |
|  1:  |  `∿`    | sine waves are the eeriest |
|  2:  |  `if`   | set a high inertia, so notes will slide around |
|  3:  |  `Wf`   | wait 15 frames |
|  4:  |  `~c`   | start a vibrato |
|  5:  |  `Wf`   | wait 15 frames |
|  6:  |  `Wf`   | wait 15 frames |
|  7:  |  `>1`   | fade out slowly |

The next instrument uses random wavefunctions to sound edgy and percussive:

| position | command | description |
|-----|---------|-------------|
|  0:  |   `C`     | play a C note |
|  1:  |  `∿`    | start with some arbitrary waveform |
|  2:  |  `W7`   | wait for some amount of time |
|  3:  |  `R1`   | randomize command 1 (the waveform) |
|  4:  |  `J0`   | jump back to command 0 |

Homework:  change one parameter in the above instrument to make the "computer-blinky-noisey" sounds from early movies/shows with computers in the scene.  (Though you may also want to decrease the wait to make it sound like it's processing faster.)

The randomize command is an excellent command, and it can be applied to every other command (besides break).  It can even be applied to itself, or to another randomize command.

Our final example instrument uses arpeggios to sound fancy (lifted from [LFT's chiptracker](http://www.linusakesson.net/hardware/chiptune.php)):

| position | command | description |
|-----|---------|-------------|
|  0:  |   `#_`     | start with white noise |
|  1:  |  `W3`    | wa |
|  2:  |  `_Π`   | switch to square wave |
|  3:  |  `Δ6`   | change the wave's duty |
|  4:  |  `>1`   | fade out slowly |
|  5:  |  `C`   | hit high C |
|  6:  |  `W3`   | wait 3 frames |
|  7:  |  `G`   | hit G |
|  8:  |  `W3`   | wait 3 frames |
|  9:  |  `Eb`   | hit E flat |
|  a:  |  `W3`   | wait 3 frames |
|  b:  |  `C`   | hit C |
|  c:  |  `W3`  | wait 3 frames |
|  d:  |  `J7`  | jump back to command 7 |

It fades out over time, which is a nice effect.  Try adding some randomizer commands to see what you can come up with!


### Track Editor

Mostly cemented down.  A track "tick" is the smallest unit of time that you can play one note and then play a different note, based on the track editor.  This boils down to exactly `song_speed` frames.  The track length (like a measure length) is measured in how many of these ticks, from 4 to 64 (in steps of 4).

**IMPORTANT!**  When attempting to play notes, add a nonzero track volume.  You may also want to set the octave using the commands below, and the instrument.


| name | values | description |
|------|--------|-------------|
| break |  `04-64`  | breaks/fills until absolute time, or quits track commands if equal/ahead |
| octave | `OX`, with `X=0-6`, `==`, `+X` or `-X`, `/X` or `\X` with `X=1-2`  | absolute octave `OX`, reset to instrument value `==`, or relative changes (`+X` or `-X` with ceiling, `/X` or `\X` for wrap around)|
| instrument | `IX`, with `X=0-3` | switch to instrument `X` |
| volume | `VX`, with `X=0-f` | sets track volume |
| note | `C, C#, ..., Bb, B, C, ... Eb` | plays a note, second partial octave is shaded funny |
| wait | `WX`, with `X=0-f` | pauses command evaluation for `X` ticks (still sounds last note if applicable) |
| note and wait | `NX`, with `X=0-f` | hits a note relative to last previous note (0, 4, 8, c) -> (0, +1, +2, -1) semitones and then waits (0,1,2,3) -> (1, 2, 3, 4) ticks; e.g. 5 means play a note up from previous, and then wait 2 ticks. |
| fade in | `<X`, with `X=0-f` | sets change-in-volume-over-time to `+X` units (1 unit of volume per tick) |
| fade out | `>X`, with `X=0-f` | sets change-in-volume-over-time to `-X` units |
| vibrato | `~X`, with `X=0-f` | the amplitude is set by the least significant two bits (0-3), and the rate is set by the most significant two bits (0, 4, 8, c). |
| inertia | `iX`, with `X=0-f` | note slides |
| transpose | `TX`, with `X=0-f` | GLOBAL transpose song.  `T0` resets to no transpose, anything else adds to `song_transpose` mod 12. |
| speed | `SX`, with `X=0-f` | set song speed (`song_speed = 16-X`), larger X is a faster song (smaller tick size) |
| length | `LX`, with `X=1-g` | set track length to `4*X` ticks |
| randomize | `RX`, with `X=0-v` | randomizes the parameter of the command at location `X` |
