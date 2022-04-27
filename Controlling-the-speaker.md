The speaker can be controlled with the standard Arduino `tone` function. The speaker is connected to the `A0` analog pin on the XIAO RP2040

# `tone` Documentation
Can be found [here](https://www.arduino.cc/en/reference/tone)

If you're musically inclined, [this](https://docs.arduino.cc/built-in-examples/digital/toneMelody) tutorial explains how to play melodies and supplies `#define`s for different notes

# Example Code
```C++
#include <Arduino.h>

int tonepin = A0;

void setup() {
}

void loop() {
  // play a note for 200 ms:
  tone(tonepin, 440, 200);

  // play a note for 500 ms:
  tone(tonepin, 494, 500);

  // play a note for 300 ms:
  tone(tonepin, 523, 300);
}
```