We're going over the course of this tutorial to program and build a simple program for the bitbox console on ubuntu. I'm trying it on a 13.04 Ubuntu, so adapt accordingly.

# Compiler setup

We're going to get a build environment to compile to ARM Cortex M4 bare metal, including the compiler,  the libraries and a command line debugger.

First, we need to be sure that the standard gcc / make / ... are present for your computer. We will not use gcc to target the board, bu to build the emulator. However, make will be used for any of those.

Then, we're going to install a cross compilator, namely a version of GCC running of the PC but targeted at our console, with no OS or libs to use. We're going to use the excellent work done by the gcc arm embedded team, which makes the process a breeze : see https://launchpad.net/gcc-arm-embedded

For ubuntu, there's even a PPA which tracks the project for us. Spoiled, I tell you.

First, install some development tools ; open a terminal and input

    sudo apt-get install build-essentials
    sudo add-apt-repository ppa:terry.guo/gcc-arm-embedded
    sudo apt-get update
    sudo apt-get install gcc-arm-none-eabi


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

[image of the board in debugging mode](IMG_5103b.jpg)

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

Links

Those links will help you understand how to setup such a toolchain (hint, the right google query is "toolchain linux stm32")

http://www.wolinlabs.com/blog/linux.stm32.discovery.gcc.html
http://fun-tech.se/stm32/
http://www.triplespark.net/elec/pdev/arm/stm32.html (beware they're using JTAG )

# The emulator

To compile your project with the emulator under linux, you'll need build-essential and libsdl1.2-devel

The emulator also exposes the same functions defined in kernel.h with the emulator.
Which means that the same game can be compiled with the emulator or on the board - up to a certain point ...

# Discovering the Kernel

first, ensure your toolkit is all OK and that you can upload a premade game, or that the emulator is present.

The main hw functions are exposed through drivers, named kernels. They are very simple hardware interfaces, and can be completed by engines which will give you tiles, sprites, ... all of those extra features are not in a kernel. note : currently there's only one kernel, which can drive the gamepad, video 640x480@60fps, and sound.

You will have to compile the kernel within your game (it's tiny, made of a few .c / .h files)
The main interface to the kernel in the kernel.h file.

The kernel will run the main loop, your game will not have access to it.
the kernel API exposes the following main elements in kernel.h (as a C library) :

 * a game_init call back :

Initialize everything on your game, setup variables ...
   
 * a game_frame callback
  do what is needed every frame, like getting user input, moving sprites x/y/frame , .... , using the global integer "frame".

There, we will be reading the joystick and updating two variables x and y.

 * a global variable "gamepad1"
  the gamepad is simply an uint16, with 1 bit for each button. There are macros to check if a key is pressed or not.

* a void game_line (void) callback
* uint16_t draw_buffer[641]
* line : an int

The callback is called before each line is blit on the screen. You should draw each line (everytime) by blitting your screen line to the buffer, being given a line number (from 0 to 479). You have ~5k cycles to blit your graphics.
 draw_buffer is the buffer of 640 uint16 pixels to draw the line on, and an int to know which line we will be drawing (from 0 to 479).

 You can blit however you want, do what you want in 5k cycles per line : from aligned memsets (2 pixels at a time, word by word transfers, very quick) to full antialiased, rotozommed, alpha blurred sprites (very expensive - tiny sprites !) : you do it & tune it (that's part of the fun) !

 Of course, building a library / engine that you can reuse & tune from game to game is useful, but sometimes, the ad-hoc just blit it (tm) engine is simpler !

 NB : the last elements of the buffer (non visible ones), namely draw_buffer[640] and next, should be zero, but the buffer itself is 1024 wide, so you can overdraw a bit if it's easier on you tile and then reset to black.

# Hello, bitbox kernel !
Now, we're going to examine the test_kernel program. It will just provide a sample display and let us check if the controller is well plugged.

Feel free to experiment with it by modifying it.

We're importing the bitbox kernel and common libraries.

    #include <kernel.h>
    #include <string.h> // memset

Then, we're declaring two variables x and y to track the cursor position

volatile int x,y;
// x and y  should be volatile since the vga thread must see the changes to x and y
// which are running in the main thread 


The game_init will be simple as we won't use it !

    void game_init()  {}

In the game_frame callback, we're going to manage the cursor movement, based on the PRESSED macros.


    void game_frame()
    {
        if (PRESSED(up) && y>-240) y--;
        if (PRESSED(down) && y<240) y++;
        if (PRESSED(left) && x>-320) x--;
        if (PRESSED(right) && x<320) x++;
    } // simple, uh ?


and now that our scene is ready (ie we have x and y :) we will display it : that's for the game_line callback which will be outputting VGA lines.

    void game_line()
    // called from VGA kernel
    {   
        // clear the line with a repeating red/black gradient
        for (int i=0;i<640;i++) draw_buffer[i] = line%0x0f; 

        draw_buffer[640]=0; // force pixel after screen to black.
   
        // first oblique line (behind)
        for (int i=0;i<128;i++)
            draw_buffer[line+i] = (i/8)<<4;

        // square "effect"
        if ((line-frame*2)%128 <64)
            for (int i=200;i<200+256;i++)
                draw_buffer[i]|=0x777; // you can modify the buffer

        // second oblique line (front)
        for (int i=0;i<64;i++)
            draw_buffer[640-line-i] = (i/4)<<8;

        // display gamepad state as an inverse video point
        if (line==200+y)
        {
            draw_buffer[320+x]^=0xfff;
        }
    }

please compile it with make and seethe result on a SDL window or upload it on the bitbox : your first program is finished !


remember however that you don't have the memory for a full frame, so you can't "draw" something in vram, nor remember last frame : you CANNOT have a framerate lower than 60fps.

The whole program is available on git

And now, what next ? Well, let's program a full game ! Also, if you want to go deeper in the documentation, please peruse STM32f4 reference manual, datasheet, ARM ref manual and this post by example http://www.theresistornetwork.com/2013/09/arm-bare-metal-programming.html