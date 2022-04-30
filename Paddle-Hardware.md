The paddle is a very simple device called a potentiometer. The schematic symbol for it looks like this:
IMAGE OF SCHEMATIC

A potentiometer is a variable resistor. As you turn it, the resistor value changes and adjusts the voltage at the middle pin. As you turn it all the way to one side, the voltage goes to 0. As you turn it all the way to the other side, the voltage goes to 3.3v (the highest value the RP2040 can read) The RP2040 can read this voltage and use it to determine the position of the potentiometer.

You can read the position of the paddle [using the `readPaddle()` function](https://github.com/grantbreaksthings/keygame/wiki/Controlling-the-buttons-and-paddle#readpaddle)

If you've ever played Pong on an Atari 2600, the paddle controller worked the same way!
PADDLE CONTROLLER