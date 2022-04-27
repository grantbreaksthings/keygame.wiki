# `KeygameInputs` Functions

## `readPaddle()`
*Parameters:* None

*Returns:* integer between 0 and 1024.

Read the current position of the paddle. All the way to one side is 0, all the way to the other side is 1024.

## `upPressed()`
*Parameters:* None

*Returns:* True if the up button was pressed, False otherwise

## `downPressed()`
*Parameters:* None

*Returns:* True if the down button was pressed, False otherwise

## `leftPressed()`
*Parameters:* None

*Returns:* True if the left button was pressed, False otherwise

## `rightPressed()`
*Parameters:* None

*Returns:* True if the right button was pressed, False otherwise

## `aPressed()`
*Parameters:* None

*Returns:* True if the A button was pressed, False otherwise

## `bPressed()`
*Parameters:* None

*Returns:* True if the B button was pressed, False otherwise

## `pressed(const byte button)`
*Parameters:* A button mask
*Returns:* Boolean. True if the button in that mask was pressed, False otherwise.

Check to see if a button has been pressed. This uses the button `#define`s.

## `rawRead()`
*Parameters:* None
*Returns:* The raw value from the button shift register. 

Each button sets a different bit in this value. See `#define`s for more info.