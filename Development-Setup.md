We're going over the course of this tutorial to program and build a simple program for the bitbox console on ubuntu. I'm trying it on a 13.04 Ubuntu, so adapt accordingly.

Please note that you can compile under [[Haiku OS|DevelopmentHaiku]] or even [[Windows|DevelopmentWindows]]

# Compiler setup

We're going to get a build environment to compile to ARM Cortex M4 bare metal, including the compiler, the libraries and a command line debugger.

First, make sure that the standard `gcc` / `make` / ... are present for your computer. We will not use `gcc` to target the board, but to build the emulator versions of the games. However, `make` will be used to build both the bitbox binaries and the host-platform (emulated) binaries for the games/kernels.

Next, we're going to install a cross compiler, namely a version of GCC running on the PC but targeted at our console, with no OS or libs to use. We're going to use the excellent work done by the gcc arm embedded team, which makes the process a breeze.  It's already in the mainstream Ubuntu repositories.

First, install some development tools; open a terminal and input
```bash
    sudo apt-get install build-essentials
    sudo apt-get update
    sudo apt-get install gcc-arm-none-eabi
    sudo apt-get install libsdl1.2-devel
```
The last one is useful for creating the emulated versions of your games/kernels.

## Testing the compilation

Get the sample bitbox SDK on the website, either via a `git clone https://github.com/makapuf/bitbox` or download the source and untar it.  Whatever directory you choose, do an `EXPORT BITBOX=/absolute/path/to/the/bitbox` in your .bashrc file, and make sure to `source ~/.bashrc` to add a BITBOX environment variable.

Then go to the kernel_test directory and then type `make`.  If successful, congratulations, you just built your first bitbox application!  If not, make sure you have all the necessary libraries/programs installed, and that `echo $BITBOX` displays the path to your bitbox SDK.

You will also notice in the root bitbox SDK directory:  the main files are under lib and headers, and each application has its own subdirectory.  You can compile other applications by entering them and typing `make`.

## Bitbox emulation

As mentioned earlier, the standard `make` for each project will build an emulated version binary (APPLICATION_emu) for your host platform.  You can test it out by running `./APPLICATION_emu`.

Internally, the emulator also exposes the same functions defined in kernel.h.
Which means that the same game can be played on the host platform or on the board - up to a certain point...


# Uploading

To upload to the board, the simplest (but least flexible) route is to put files on the microSD card.  You will flash the main memory from here. The first bootloader (which role is only to load the second one on the card) will not me modified, but you will be flashing the main Flash. So you cannot modify the 1st_boot bootloader, but you can modify the 2nd_boot bootloader as well as upload games to play. 

The remainder of this article deals with more hardware intensive options.  You can use a stlink debug interface (main option now) or directly to the board using USB dfu protocol.  

## Uploading using SWD debug interface

You will need a stlinkv2-compatible discovery board for that. Those can be inexpensive boards from ST, useful for experimenting with STM MCUs. (not necessarily an stm32f4 one)

![image of the board in debugging mode](http://2.bp.blogspot.com/-Yra24VNB8sw/U_4WxnxSbKI/AAAAAAAAAJ8/pEfoL639fY0/s1600/plug_swd.jpg)

Connect the 4-pin SWD interface to the SWD interface of bitbox and the power from the Discovery to your board. Beware that the connexions on the bitbox are (as rev 0.1) gnd-IO-Clk-Vcc, while the connectors on the Discovery are Vdd, CLK, Gnd, IO.

Disconnect the two jumpers on the Discovery to let it program the bitbox instead of the embedded microcontroller.

### Software setup

  * first, download stlink from texane (https://github.com/texane/stlink), compile it & install it.
  * use st-flash to flash the binary file to SRAM or Flash

example commands (see the whole tutorial on flashing there)

   st-flash write 0x8000000 mygame.bin (for flash)

There is GUI option also in the recent versions of stlink

### Uploading directly to the board 

Note : this part has to be refined and developed !!

 - boot on the bootloader
 - use dfu-util on the binary

## Uploading using micro USB

Here be dragons.

# Debugging with hardware

Optionally, if you have a st-link v2 compatible board, you will be able to connect and inspect your dev board live.
You'll be able to see it all on the device it self, it's 1e100 times more easier than "LED debugging" ...

 * Step by step running, hardware breakpoints ? Check.
 * SRAM Memory value access ? check.
 * Flash value reading ? Check.
 * Hardware counter values & configuration ? check.
 * Hardware DMA configuration & values read ? check.
 * Read / Set Pins values ?  check

You get the idea : since everything is mapped in memory and you have access to read memory.

run st-util from texane (see uploading to the board) in a separate terminal which will be serving on port 4242 locally

    st-util

then run gdb & connect to the remote
    gdb
    > target ext remote :4242

(I like to have a "make debug" ready in my command files to check I'm debugging the right binary)
Don't forget to *load* your binary to the device

    load

If you just modified your source code, you can do

    make
    load
    run

don't forget to build your binaries including debug symbols with -g
then position breakpoints, disp values (including using stm32f4xx.h types direct from memory, ex :

    p *(GPIO_Type*) 0x4002000) to see all GPIOA registers

# Links

Those links will help you understand how to setup such a toolchain (hint, the right google query is "toolchain linux stm32")

http://www.wolinlabs.com/blog/linux.stm32.discovery.gcc.html
http://fun-tech.se/stm32/
http://www.triplespark.net/elec/pdev/arm/stm32.html (beware they're using JTAG )


# What next?

You can proceed to use the kernel in [[Kernel Tutorial]], or start downloading games from [[Software Index]], understanding their source, and/or playing them!