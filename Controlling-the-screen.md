The screen can be driven with the U8G2 library. 

# Docs
Documentation for this library can be found [here](https://github.com/olikraus/u8g2/wiki)

# Default Constructor
U8G2 supports a huge amount of different displays. This is the constructor that the keygame supports
```C++
// Include all the necessary libraries
#include <Arduino.h>
#include <U8g2lib.h>
#include <SPI.h>

// Use this constructor for the screen. Just copy paste it!
U8G2_SH1106_128X64_NONAME_F_4W_HW_SPI u8g2(U8G2_R0, /* cs=*/ D7, /* dc=*/ D1, /* reset=*/ D3);
```

# Example Code
Prints `Hello World!` to the screen
```C++
#include <Arduino.h>
#include <U8g2lib.h>
#include <SPI.h>

// Use this constructor for the screen. Did you copy paste it? :)
U8G2_SH1106_128X64_NONAME_F_4W_HW_SPI u8g2(U8G2_R0, /* cs=*/ D7, /* dc=*/ D1, /* reset=*/ D3);

void setup(void) {
  u8g2.begin();
}

void loop(void) {
  u8g2.clearBuffer();         // clear the internal memory
  u8g2.setFont(u8g2_font_ncenB08_tr); // choose a suitable font
  u8g2.drawStr(0,10,"Hello World!");  // write something to the internal memory
  u8g2.sendBuffer();          // transfer internal memory to the display
  delay(1000);  
}

```