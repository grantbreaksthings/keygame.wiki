Shift registers are a really cool piece of kit! They are used for all sorts of things, but I used them here to connect additional buttons to the keygame.

The RP2040 XIAO only has 10 pins we can work with. One is for the speaker, one is for the paddle, and the screen needs five. There's only three left! How can we use that to drive 6 buttons?

That's just enough pins left to drive a shift register!

# What is a shift register?

Lets break it down into two different definitions:
1. Register. Used in computer hardware to describe something that holds data.

Our shift register just holds (registers) 8 bits of data. It gets each bit by reading a pin, and we hooked our pins up to buttons. Therefore, a each bit in the register is one button. If the button is pressed, that bit goes high in the shift register. If the button is not pressed, that bit goes low. 
 
2. Shift. In computer hardware, shifting is moving bits to the left or the right
Shifting bits looks like this:

Take 00110100 and shift it to the right.

```
00011010 // shift one bit to the right
00001101 // shift two bits to the right
00000110 // shift three bits to the right
```

In a shift register, you can actually take a bit and shift it completely *out* of the register and onto a data pin. For example:

Take the binary number `00110100` and shift it to the right. As each bit leaves the right hand side of the register, pop it out onto the data pin

```
-------- D
00101010 X // Unshifted
00010101 0 // Shift one bit to the right, and pop out a 0
00001010 1 // shift two bits to the right, and pop out a 1 
00001101 0 // shift three bits to the right, and pop out another 0
```

That's it. A Shift Register is just a chip that stores 8 bits of data that you can then shift out onto a single pin. Note. That is a SINGLE pin. As in ONE. You can read the state of 8 buttons from ONE PIN. See where this is going?

# Putting it together

Each bit in the keygame is a button. To be exact, it's hooked up like this:

```
Bit 0: Up
Bit 1: Down
Bit 2: Left
Bit 3: Right
Bit 4: A
Bit 5: B
Bit 6: Unused (always zero)
Bit 7: Unused (always zero)
```

So if you pressed Up and A, the contents of the shift register would be
```
XXBARLDU
--------
00010001
```

So if you pressed A, B, and Down, the contents would be
```
XXBARLDU
--------
00110010
```

Now that those bits are in the register, we can shift them out and read them all on one pin!


A, B, and Down Pressed. Shift six times to get all the data out of the register.
```
XXBARLDU Data Pin
00110010 X        // Unshifted
---------------------------
00011001 0        // Shift out an unpressed up button
00001100 1        // Shift out a pressed down button
00000110 0        // Shift out an unpressed left button
00000011 0        // Shift out an unpressed right button
00000001 1        // Shift out a pressed A button
00000000 1        // Shift out a pressed B button
```

That's the basics of how a shift register works!
