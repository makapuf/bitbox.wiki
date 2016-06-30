This is the wiki page for the 16-color palette, 16x16 pixel tile/sprite game and music editor being developed at [this github repository](https://github.com/lowagner/bitbox-modes#palette16tile).

Development can be read up on at the [Pyra forums](https://pyra-handheld.com/boards/threads/integrated-game-music-sprite-editor-for-the-bitbox.77607), and some older stuff [here](https://groups.google.com/forum/#!topic/bitbox-console/PydirhIrXyE).

## User Manual

Hit select to change edit-mode.

### Instrument Editor

If you're trying to make an instrument and it doesn't make any sound, make sure to add a *note*.  For the melodic waveforms (sine wave, triangle, saw, or square wave), you need to add a note for it to make sound.  (Also should ensure a nonzero volume, but each time you hit a note the volume is set to some default, though you can easily change it from there.)  For the noise waveforms (white noise, red noise, violet noise), you don't need to specify a note, the noise will begin when the noise waveform is encountered in the instrument command list.

Also make sure to add some wait commands (e.g. `W4`) when changing waveforms or volumes or anything really.  The instrument commands are all parsed immediately unless there is a wait.  

#### Instrument Commands

| name | values | description |
|------|--------|-----------------------|
| break |  `00`  | ends the instrument commands early |
| side | `sh, L_, _R, LR` | puts audio output into left/right channels (or none, shh) |
| waveform | `∿, ∧∨, //, ..., #-, ...` | sine, triangle, saw, square, and various noise waveforms |
| volume | `VX`, with `X=0-f` | sets instrument volume |
| note | `C, C#, ..., Bb, B, C, ... Eb` | plays a note, second partial octave is shaded funny |
| randomize | `RX`, with `X=0-f` | randomizes the parameter of the command at location `X` |
| wait | `WX`, with `X=0-f` | pauses command evaluation for `X` frames (still plays notes if applicable) |
| fade in | `<X`, with `X=0-f` | sets change-in-volume-over-time to `+X` units |
| fade out | `>X`, with `X=0-f` | sets change-in-volume-over-time to `-X` units |
| vibrato depth | `~X`, with `X=0-f` | the bigger `X` is, the wider the frequency swing in vibrato |
| vibrato rate | `𝜈X`, with `X=0-f` | the bigger `X` is, the faster the vibrato frequency |
| note inertia | `iX`, with `X=0-f` | the bigger `X` is, the more the instrument will slide between notes |
| bitcrush | `◣X`, with `X=0-f` | crunches the sound a bit.  only values `X<=7` make sense. |
| duty | `ΓX`, with `X=0-f` | sets the point at which pulse wave transitions from min to max (`X=8` is a square wave) |
| duty delta | `ΔX`, with `X=0-f` | sets the change-in-duty-over-time to X units |
| jump | `JX`, with `X=0-f` | jump to track command `X`.  make sure there's a wait (e.g. `W4`) between `X` and the jump point (if `X` is earlier) |