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
4. Your window for board URLs might be blank, that is ok. I have added some other boards URLs already that you can see here
![](https://github.com/grantbreaksthings/keygame/blob/825fd895753f6c506c9fcf66c9fe2c0088ef2f5d/docs/rp2040_install/step4.png)
5. Copy paste this text onto an empty line and click ok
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