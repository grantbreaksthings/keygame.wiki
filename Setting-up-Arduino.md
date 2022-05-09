## Installing Arduino
The Arduino community has provided excellent documentation for installing the Arduino integrated development environment (IDE). We will be using IDE-V1, as IDE-V2 is not documented as well just yet.

### Getting Arduino
https://docs.arduino.cc/software/ide-v1
### Installing on Linux
https://docs.arduino.cc/software/ide-v1/tutorials/Linux
### Installing on Mac
https://docs.arduino.cc/software/ide-v1/tutorials/macOS
### Installing on Windows
https://docs.arduino.cc/software/ide-v1/tutorials/Windows

## Getting the keygame Dependencies
### Seeed XIAO RP2040
The keygame uses a small module called the Seeed XIAO RP2040, created by Seeed Studios. This module is essentially the brain of the keygame. It contains the main microcontroller (RP2040) that powers the whole system. 
This module is supported in Arduino, instructions for Arduino installation can be found here:

https://wiki.seeedstudio.com/XIAO-RP2040-with-Arduino/#software-setup

I am not a big fan of their installation instructions, so I will try to explain it more clearly below:

1. Open the Arduino IDE

![](https://github.com/grantbreaksthings/keygame/blob/825fd895753f6c506c9fcf66c9fe2c0088ef2f5d/docs/rp2040_install/step1.png)

2. Go to File > Preferences

![](https://github.com/grantbreaksthings/keygame/blob/825fd895753f6c506c9fcf66c9fe2c0088ef2f5d/docs/rp2040_install/step2.png)

3. Click the button next to Additional Board Manager URLs

![](https://github.com/grantbreaksthings/keygame/blob/825fd895753f6c506c9fcf66c9fe2c0088ef2f5d/docs/rp2040_install/step3.png)

4. Your window for board URLs might be blank, that is OK. I have added some other boards URLs already that you can see here

![](https://github.com/grantbreaksthings/keygame/blob/825fd895753f6c506c9fcf66c9fe2c0088ef2f5d/docs/rp2040_install/step4.png)

5. Copy paste this text onto an empty line and click OK
```
https://files.seeedstudio.com/arduino/package_seeeduino_boards_index.json
```

![](https://github.com/grantbreaksthings/keygame/blob/825fd895753f6c506c9fcf66c9fe2c0088ef2f5d/docs/rp2040_install/step5.png)

6. Close out of those windows and go to Tools > Board > Board Manager

![](https://github.com/grantbreaksthings/keygame/blob/825fd895753f6c506c9fcf66c9fe2c0088ef2f5d/docs/rp2040_install/step6.png)

7. In this window, search for the `seeed xiao RP2040`

![](https://github.com/grantbreaksthings/keygame/blob/825fd895753f6c506c9fcf66c9fe2c0088ef2f5d/docs/rp2040_install/step7.png)

8. Click the Install button. 

![](https://github.com/grantbreaksthings/keygame/blob/825fd895753f6c506c9fcf66c9fe2c0088ef2f5d/docs/rp2040_install/step8.png)

9. Close out of that window and see if the `Seeed XIAO RP2040` board is available in your boards menu. If it is, select it

![](https://github.com/grantbreaksthings/keygame/blob/825fd895753f6c506c9fcf66c9fe2c0088ef2f5d/docs/rp2040_install/step9.png)


### `u8g2` OLED Screen Library
The screen on the keygame is an SH1106 based SPI driven OLED display. This display can be driven by the `u8g2` library. The documentation and source code for this library can be found here

https://github.com/olikraus/u8g2

Installing this library is pretty simple

1. In the Arduino IDE, go to Tools > Manage Libraries

![](https://github.com/grantbreaksthings/keygame/blob/c2f5a7aa9a29fed787cf472cce414ec78f848bd2/docs/u8g2%20install/step1.png)

2. In the Libraries Manager window, search for `u8g2`

![](https://github.com/grantbreaksthings/keygame/blob/c2f5a7aa9a29fed787cf472cce414ec78f848bd2/docs/u8g2%20install/step2.png)

3. Find the U8G2 library. You may have to scroll a bit

![](https://github.com/grantbreaksthings/keygame/blob/c2f5a7aa9a29fed787cf472cce414ec78f848bd2/docs/u8g2%20install/step3.png)

4. Install the library

![](https://github.com/grantbreaksthings/keygame/blob/c2f5a7aa9a29fed787cf472cce414ec78f848bd2/docs/u8g2%20install/step4.png)

5. Check File > Examples. If File > Examples > u8g2 exists, the install was successful

![](https://github.com/grantbreaksthings/keygame/blob/c2f5a7aa9a29fed787cf472cce414ec78f848bd2/docs/u8g2%20install/step5.png)

### keygame Libraries
These are libraries that were written expressely for the keygame. I wrote them and intend to support them.

1. Clone this repo to your local machine
2. Inside of the repo, navigate to `keygame/arduino-software` and find the file called `KeygameInputs.zip`
3. Open up your Arduino IDE and click Sketch > Include Library > Add .Zip Library...
![Sketch > Include Library > Add .Zip Library...](https://github.com/grantbreaksthings/keygame/blob/main/docs/wiki/keygame_install/include-lib-1.png)
4. Find where the `KeygameInputs.zip` file is on your machine and select it. Arduino will handle the install from there
![Find, Click OK to install](https://github.com/grantbreaksthings/keygame/blob/main/docs/wiki/keygame_install/2.png)