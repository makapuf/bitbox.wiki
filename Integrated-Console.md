Here are a few discussions about a Pico8-like environment for the bitbox console.

pico-8
------

Just as a reminder, pico-8 is 
- 128x128 16 color fixed palette
- lua scripting
- Integrated Sprite / SFX / music / code / map editor
- mouse+kb input
- 32k games
- sound is 4Channels blips
- map is 128x32 cels (layers ?)
- 128 sprites 8x8 

see the pico-8 website [here](http://www.lexaloffle.com/pico-8.php).

bitbox-related
--------------

Works in progress:
- [0xff](https://github.com/makapuf/bitbox-0xff)
- [16](https://github.com/lowagner/bitbox-16)

Either we can do a pico8 execution engine or do something like it for the bitbox.

maybe we can aim at using a sprite/tile engine, using 256x200 resolution (black borders)

source of games should be available / editable i think with a possibility to edit everything
load/save from one unique file (to SD or flash memory), possibly compressed

execution engines
-----------------

must be able to recover source (no bytecode interpreter), but maybe we can store the AST only (or sth like that). Most 8-bit computers work with "tokenized" sources, where keywords are replaced with special bytes, numbers are encoded as int32, etc.

  platform   |  size                       | nice to use                |  implementation ease  |  gamedev ease   | implementations
 ----------- | --------------------------- | -------------------------- | --------------------- | ------------- | -----------
  LUA        |  [recommended: 256k/64k, Min 128/32](http://wiki.eluaproject.net/FAQ#minimumrequirements) |  ++, known by many         |  + (already exists)   |  ++     | elua, lua, luajit     
  python     |  [256k/64k](http://forum.micropython.org/viewtopic.php?t=28)  tinypy does pyc         |                            |    ??                 |  ??    | [micropython](https://github.com/micropython/micropython) tinypy      
  forth      |  ++                         | -- weird syntax for some   |  see [Mako console](https://github.com/JohnEarnest/Mako)!   |  -    | [JonesForth](http://git.annexia.org/?p=jonesforth.git;a=blob_plain;f=jonesforth.S;hb=HEAD) 
basic        | ++ (94K/16K for mmbasic) | + | + | +   | [mmbasic](http://mmbasic.com/), [ubasic](https://github.com/adamdunkels/ubasic), [TinyBasicPlus](https://github.com/BleuLlama/TinyBasicPlus)
  Squirrel   |  ++                         | + C-like syntax, classes   |  ++                   |        | http://squirrel-lang.org/
  Javascript | 256k/92k or less            | ++                         | + |  +  | [JerryScript](https://github.com/Samsung/jerryscript), [Espruino](https://github.com/espruino/Espruino), [duktape](http://duktape.org/) 
  custom     |  ++                         | ? can                      |  --                   |  +           

Interesting read: [the picobit scheme system](http://www.ccs.neu.edu/home/stamourv/papers/picobit.pdf) however the compiler to bytecode is targeted to be running on PC, not on device. The VM is interesting though.
