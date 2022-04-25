# RP2040 Documentation
The RP2040 is the microcontroller that powers the keygame. This microcontroller is underneath the metal shield on the Seeed XIAO RP2040. It has fantastic documentation and is very powerful.

[Official Documentation by the Raspberry Pi Foundation](https://www.raspberrypi.com/documentation/microcontrollers/rp2040.html)

[Datasheet](https://github.com/grantbreaksthings/keygame/raw/main/docs/rp2040_documents.zip)

# Seeed XIAO RP2040 Documentation
The Seeed XIAO RP2040 is a module that contains the RP2040 and some additional circuitry to drive it.

[Official Documentation by Seeed Studios](https://wiki.seeedstudio.com/XIAO-RP2040/)

[Schematic and Board Files](https://github.com/grantbreaksthings/keygame/blob/main/docs/seeed_xiao_rp2040_documents.zip)

# SH1106 Documentation
The SH1106 is a tiny chip that drives the OLED display. It can be driven many different ways (Parallel, I2C, SPI), but we are driving it with SPI

[Datasheet](https://github.com/grantbreaksthings/keygame/blob/main/docs/sh1106_documents.zip)

# 74HC165 Documentation
The 74HC165 is a parallel in, serial out shift register. We use it to read the buttons on the keygame. It's part of the extremely common 7400 series logic family and is manufactured by many different companies. Texas Instruments provides a very good datasheet for this part. You can use this datasheet, even if the 74HC165 on your keygame is not manufactured by Texas Instruments

[Datasheet](https://www.ti.com/product/SN74HC165)
