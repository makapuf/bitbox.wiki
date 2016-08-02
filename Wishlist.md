### games homebrewed for bitbox:
- [ ] platformer
- [ ] RPG/adventure
- [ ] 3d air combat:  suggested code name, StarBox 8
- [ ] doom-style FPS with raycasting
- [x] [music player](https://github.com/lowagner/bitbox-noisebox) which can use user button input to change songs
- [ ] ?

### utilities / libraries
- [x] [raycasting library](https://github.com/makapuf/bitbox-bitcaster)
- [ ] examples with newlib (need to define _sbrk etc.)
- [ ] a "test" C++ example directory (using new, delete, etc.)
- [ ] code to use a USB MIDI controller (like a USB piano)
- [ ] ogg decoder (do we have enough RAM?) [see here for simple implementation](https://github.com/nothings/stb)
- [ ] ?

### meta-games:
- [ ] [pico-8](http://www.lexaloffle.com/pico-8.php)-like game-builder/designer (see [[Integrated Console]]), share pictures to share the games:  save and run these games from SD card
- [ ] chip8 engine
- [ ] Z-Machine interpreter (for Zork and the like)
- [ ] ?

### ports / emulators:
- [ ] gameboy emulator:  want to run roms from SD card, not from flash
- [ ] NES emulator:  after getting it to work in the first place, also run [small] roms from SD card
- [ ] Uzebox emulator:  run ROMS from SD card - https://github.com/uzebox/uzebox
- [ ] [Atari 2600 emulator](http://stella.sourceforge.net/)
- [ ] ?

### porting an operating system
is it possible to do these (or if not, some explanation...)
- [ ] [contiki OS](http://hitmen.c02.at/html/tools_contiki.html)
- [ ] [Free RTOS](http://www.freertos.org/FreeRTOS-for-STM32F4xx-Cortex-M4F-IAR.html)
- [ ] [microkernel RTOS](https://github.com/echronos/echronos)
- [ ] [NuttX RTOS](http://nuttx.org/)
- [ ] [Frosted](https://github.com/insane-adding-machines/frosted)
- [ ] ?

### kickstarter/indiegogo/crowdsupply

once we get a good set of games (see above), it might be nice.  

some "stretch" goals or possible rewards:
* cool case options...?
  * NES style plastic case
  * aluminum case
* battery powered option (maybe with a charger circuit thrown in)
  * make a "headless" 8-bit music box (just plug in headphones, use user-button music player software)
* some interesting UEXT modules:
  * piezo speaker
  * ethernet
  * ambilight-style LED bar
  * other ideas [here](https://groups.google.com/d/msg/bitbox-console/NY-y84V9vkY/qUuqmP61UhkJ)