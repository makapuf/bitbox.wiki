So you got a bitbox, and now how do you use it?  It is very easy.

## Running included game

Generally the bitbox ships with an included game in flash memory. Which one depends on my mood (or your wish), but it can easily be changed (see next section).

1. plug in a USB keyboard or some [[supported controllers]], and connect the bitbox via VGA into a monitor/TV.

2. Add power via microUSB or power pins. Play game.

## Flashing new games

For a list of available games, see the [[Software Index]], and proceed as follows:

1.  Get a microSD card, and format it as FAT32.

2.  From the [bitbox SDK] (https://github.com/makapuf/bitbox) or a [bitbox binary release] (https://github.com/makapuf/bitbox/releases), add 2nd_boot.bin to the root of your SD card. 1st bootloader is already in flash. It can be updated but you won't have to.

3.  Add other games (such as those found in [[Software Index]]) binary files (.bin) to the root of your SD card, as well as corresponding icons (.pbm files with the same filenames). Such files are available under the [binary releases on github] (https://github.com/makapuf/bitbox/releases) for different games.

4.  Plug in the SD card, plug in a USB keyboard or some controllers, and connect the bitbox via VGA into a monitor/TV.

5.  Add power via microUSB or power pins.

6.  Press user button, keep pressed and press reset button. The console will now load and boot the second bootloader. Select the game you want, press the button, wait while flashing and when the game is said to be OK, press reset.  Now the game is in flash memory, and will play anytime you start the bitbox, even without the SD card in.

7. Play game.

8. GOTO 6.

## Going further

To further your experience and start _developing_ games, you'll probably need to get a [[Development Setup]] going.  After that, it's a simple `make` in each directory.

Good luck, and make sure to ask any questions on the mailing list:  
https://groups.google.com/forum/#!forum/bitbox-console
