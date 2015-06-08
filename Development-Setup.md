We're going over the course of this tutorial to program and build a simple program for the bitbox console on ubuntu. I'm trying it on a 13.04 Ubuntu, so adapt accordingly.  Note that in recent versions of Ubuntu, you may not need to specifically add any extra repositories; everything you need is in the standard repositories.

# Compiler setup

We're going to get a build environment to compile to ARM Cortex M4 bare metal, including the compiler,  the libraries and a command line debugger.

First, we need to be sure that the standard gcc / make / ... are present for your computer. We will not use gcc to target the board, bu to build the emulator. However, make will be used for any of those.

Then, we're going to install a cross compilator, namely a version of GCC running of the PC but targeted at our console, with no OS or libs to use. We're going to use the excellent work done by the gcc arm embedded team, which makes the process a breeze : see https://launchpad.net/gcc-arm-embedded

For ubuntu, there's even a PPA which tracks the project for us. Spoiled, I tell you.

First, install some development tools ; open a terminal and input
```bash
    sudo apt-get install build-essentials
    sudo add-apt-repository ppa:terry.guo/gcc-arm-embedded
    sudo apt-get update
    sudo apt-get install gcc-arm-none-eabi
```

# Testing the compilation

get the sample bitbox SDK on the website, untar it on your source directory
go to the kernel_test directory and then type make


The main files are under lib and headers, and each application has its own subdirectory.
Congratulations, you just built your first bitbox application !

## Uploading
To upload to the board, you can use a stlink debug interface (main option now) or directly to the board using USB dfu protocol.
Uploading using SWD debug interface
### Hardware setup 

You will need a stlinkv2-compatible discovery boad for that. Those can be inexpensive boards from ST, useful for experimenting with STM MCUs. (not necesserily an stm32f4 one)

![image of the board in debugging mode](IMG_5103b.jpg)

Connect the 4-pin SWD interface to the SWD interface of bitbox and the power from the Discovery to your board. Beware that the connexions on the bitbox are (as rev 0.1) gnd-IO-Clk-Vcc, while the connectors on the Discovery are Vdd, CLK, Gnd, IO.

Disconnect the two jumpers on the Discovery to let it program the bitbox instead of the embedded microcontroller.
### Software setup
  * first, download stlink from texane (https://github.com/texane/stlink), compile it & install it.
  * use st-flash to flash the binary file to SRAM or Flash

example commands (see the whole tutorial on flashing there)

   st-flash write 0x8000000 mygame.bin (for flash)

There is GUI option also in the recent versions of stlink
Uploading directly to the board 
Note : this part has to be refined and developed !!

 - boot on the bootloader
 - use dfu-util on the binary

## Debugging
Optionnaly, if you have a st-link v2 compatible board, you will be able to connect and inspect your dev board live.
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

##Links

Those links will help you understand how to setup such a toolchain (hint, the right google query is "toolchain linux stm32")

http://www.wolinlabs.com/blog/linux.stm32.discovery.gcc.html
http://fun-tech.se/stm32/
http://www.triplespark.net/elec/pdev/arm/stm32.html (beware they're using JTAG )

# The emulator

To compile your project with the emulator under linux, you'll need build-essential and libsdl1.2-devel.  The standard "make" for each project will build an emulated version binary (YOURPROJECT_emu) for your host platform.

The emulator also exposes the same functions defined in kernel.h with the emulator.
Which means that the same game can be compiled with the emulator or on the board - up to a certain point ...

What next ? You can proceed to (beginning to use the kernel) [[Kernel Tutorial]].
