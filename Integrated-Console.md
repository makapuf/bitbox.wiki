Here are a few discussions about a Pico8-like environment for the bitbox console.

pico8
-----

Just as a reminder, pico8 is 
- 128x128 16 color fixed palette
- lua scripting
- Integrated Sprite / SFX / music / code / map editor
- mouse+kb input
- 32k games
- sound is 4Channels blips
- map is 128x32 cels (layers ?)
- 128 sprites 8x8 

bitbox-related
--------------

Either we can do a pico8 execution engine or do something like it for the bitbox.

maybe we can aim at using a sprite/tile engine, using 256x200 resolution (black borders)

source of games should be available / editable i think with a possibility to edit everything
load/save from one unique file (to SD or flash memory), possibly compressed

execution engines
--------------------

must be able to recover source (no bytecode interpreter), but maybe we can store the AST only (or sth like that)

  platform   |  size                       | nice to use                |  implementation ease  |  gamedev ease   
 ----------- | --------------------------- | -------------------------- | --------------------- | -------------
  LUA        |  -- (how small can it be ?) |  ++, known by many         |  + (already exists)   |  ++          
  python     |  ?? tinypy does pyc         |                            |    ??                 |  ??          
  forth      |  ++                         | -- weird syntax for some   |  see mako console !   |  -    
basic  | ++ | + | + (https://github.com/adamdunkels/ubasic) | +     
  custom     |  ++                         | ? can                      |  --                   |  +           


