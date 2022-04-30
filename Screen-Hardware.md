# Overview
The screen is a generic SSH1106 driven display. SSH1106 refers to the chip that sits in between the RP2040 and the actual OLED screen and allows you to control what goes on the screen. Lots of people make displays using the SSH1106.

Communicating with the screen is hard! Hard enough to where I did not write a library for it. Luckily, someone else already has. I am using the [u8g2 library](https://github.com/olikraus/u8g2/wiki) to drive the screen. This library lets you call simple functions like `drawLine` or `drawPixel` and it handles the complicated task of sending a bunch of commands to the screen to get it to do what you want. If you are interested in controlling the screen in software, [I wrote a page for it here](https://github.com/grantbreaksthings/keygame/wiki/Controlling-the-screen)

# Communication
The RP2040 talks to the screen using a protocol called SPI. SPI stands for Serial Peripheral Interface. It's a very simple and easy to use protocol that allows low powered devices like microcontrollers to talk to other peripherals.

If you're interested in SPI, I really like [Sparkfun's overview of it](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi/all)

If you do some research, you will see that you can also buy SSH1106 screens that talk with a protocol called I2C. There are a lot of benefits to I2C, but one of the downsides is it is slower than SPI. Initially I used one of these screens, but I was not happy with the framerate of the screen. When I swapped an I2C driven SSH1106 with a SPI driven SSH1106, I saw the framerate go from around 30 FPS to 100 FPS!

If you want to learn more about I2C, [Sparkfun has a great overview of this protocol as well](https://learn.sparkfun.com/tutorials/i2c/all)