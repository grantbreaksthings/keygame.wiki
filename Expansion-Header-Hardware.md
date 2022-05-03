# Overview
The keygame has two sets of expansion headers on it for additional hardware development. One on the side for power, and one on the top for data.

# The DEBUG expansion header
You might have been able to guess, but the original function of this header was providing easy access to the signals for debug. However, it also allows you to hook up things like additional buttons or drive different screens with SPI.
MORE INFO HERE

# The POWER expansion header
This expansion header breaks out power for the keygame. There are three signals, GND, 3v3, and 5v0. The RP2040 runs on 3.3 volts, and all the IO is at 3.3 volts. The 5.0 volt pin is there just because that's the voltage that the USB cable has on it.  The designers at Seeed decided to port this out to a pin, just in case you needed to work with something that takes 5.0 volts. Inside of the XIAO RP2040 is a regulator that turns 5.0 volts from USB into 3.3 volts for the RP2040.