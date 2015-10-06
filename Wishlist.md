### games homebrewed for bitbox:
- [ ] platformer
- [ ] RPG/adventure
- [ ] 3d air combat:  suggested code name, StarBox 8
- [ ] doom-style FPS with raycasting
- [ ] ?

### utilities / libraries
- [x] [raycasting library](https://github.com/makapuf/bitbox-bitcaster)
- [ ] examples with newlib (need to define _sbrk etc.)
- [ ] a "test" C++ example directory (using new, delete, etc.)
- [ ] code to use a USB MIDI controller (like a USB piano)
- [ ] ?

### meta-games:
- [ ] [pico-8](http://www.lexaloffle.com/pico-8.php)-like game-builder/designer (see [[Integrated Console]]), share pictures to share the games:  save and run these games from SD card
- [ ] ?

### ports / emulators:
- [ ] gameboy emulator:  want to run roms from SD card, not from flash
- [ ] NES emulator:  after getting it to work in the first place, also run roms from SD card
- [ ] ?

### porting an operating system
is it possible to do these (or if not, some explanation...)
- [ ] [contiki OS](http://hitmen.c02.at/html/tools_contiki.html)
- [ ] [Free RTOS](http://www.freertos.org/FreeRTOS-for-STM32F4xx-Cortex-M4F-IAR.html)
- [ ] [microkernel RTOS](https://github.com/echronos/echronos)
- [ ] ?

### cleanup / bug fixing

(I think bug fixing should rather be in the Tracker.)

- [ ] fix tiny pixel-glitches in bitbox visual output
- [ ] alphabetical order in bootloader 2, show more of the name of the game, perhaps hide "bin" extension -> added in bugtracker - or we could start making all official binary names <= 8 chars (before the .bin extension).
- [ ] ?

### kickstarter/indiegogo/crowdsupply

once we get a good set of games (see above), it might be nice.  

some "stretch" goals or possible rewards:
* cool case options...?
  * NES style plastic case
  * aluminum case
* battery powered option (maybe with a charger circuit thrown in)
* some interesting UEXT modules:
  * piezo speaker
  * ethernet
  * ambilight-style LED bar
  * other ideas [here](https://groups.google.com/d/msg/bitbox-console/NY-y84V9vkY/qUuqmP61UhkJ)