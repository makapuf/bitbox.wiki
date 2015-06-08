So you got a bitbox, and now how do you use it?  It is very easy.

1.  Get a microSD card, and format it as FAT.

2.  From the bitbox SDK (https://github.com/makapuf/bitbox), add 1st_boot and 2nd_boot binary files (.bin) to the root of your SD card.  ((.elf or .bin files??)

3.  Add other game binary files (such as those found in [[Software Index]]) to the root of your SD card.  ((Do we use the .elf files or the .bin files??))

4.  Plug in the SD card, plug in a USB keyboard or some controllers, and connect the bitbox via VGA into a monitor/TV.

5.  Add power via microUSB.  Play games.

To accomplish 2 and 3, you'll probably need to get a [[Development Setup]] going.  ((Unless can we start hosting .elf and .bin files on Github??))  After that, it's a simple `make` in each directory.

Good luck, and make sure to ask any questions on the mailing list:  
https://groups.google.com/forum/#!forum/bitbox-console
