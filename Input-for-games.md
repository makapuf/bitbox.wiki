Game input
==========

Standard macros and input
-------------------------

You need to call this function in order to get a keyboard to emulate a gamepad:

    void game_frame(void)
    {
       kbd_emulate_gamepad();
       // the rest of your code for each game frame
    }

And with the following macro, you can check whether the state of a certain key is depressed or not:

    #define GAMEPAD_PRESSED(id, key) my_gamepad_buttons[id] & gamepad_##key

where `id` is the player number (either 0 or 1 for now), and `key` is one of the following:  start, A, B, X, Y, select, L, R, etc.  You can use it like this:

    if (GAMEPAD_PRESSED(0, start))
    {
        message("player 0's start button is depressed.\n");
    }

check out https://github.com/makapuf/bitbox-polar for a good example of how things all tie together.


Ignoring held buttons
---------------------

Sometimes it is nice to remove button events from the controller once you have processed them.  For example, when a player presses start, you want to remove that from the button information, and wait for the player to press start again.  But to do this, you need a few extra variables, since `gamepad_buttons` is overwritten each `game_frame`.  You can add `my_gamepad_buttons` to manage the buttons you want persistent or not, and `prev_gamepad_buttons` to keep information about the previous state of `gamepad_buttons`.  This will help you know when a player presses a button for the first time, and when s/he is holding it down.  Notice these are both arrays since we have player 0 and 1 to worry about:

    uint16_t my_gamepad_buttons[2];
    uint16_t prev_gamepad_buttons[2];

You can define some helper macros to press and unpress buttons you care about, as well as check if a button is pressed or not:

    #define UNPRESS(id, key) my_gamepad_buttons[id] -= gamepad_##key
    #define PRESSED(id, key) my_gamepad_buttons[id] & gamepad_##key
    #define PRESS(id, key) my_gamepad_buttons[id] |= gamepad_##key

though notice:  you shouldn't UNPRESS a button (`UNPRESS(0, start)`) unless that button is pressed!  Then instead of using `kbd_emulate_gamepad()`, you can use an extra function that only registers new presses for your `my_gamepad_buttons`:

    void read_presses()
    {
        // get current state
        kbd_emulate_gamepad();
    
        // update my state using only new presses:
        for (uint8_t i=0; i<2; ++i)
        {
            // only allow button on if it's on:
            my_gamepad_buttons[i] &= gamepad_buttons[i];
            // but only add in _new_ presses to my gamepad buttons
            my_gamepad_buttons[i] |= gamepad_buttons[i] & (~prev_gamepad_buttons[i]);
        }

        // get previous state of buttons
        for (uint8_t i=0; i<2; i++)
            prev_gamepad_buttons[i] = gamepad_buttons[i];
    }

check out https://github.com/lowagner/bitbox-mmat for a good example of how things all tie together.
