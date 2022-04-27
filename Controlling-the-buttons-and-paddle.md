The buttons can be read with the `KeygameInputs` library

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

Check to see if a given button has been pressed

## `rawRead()`
*Parameters:* None
*Returns:* The raw value from the button shift register. 

Each button sets a different bit in this value

# KeygameInputs Constructors

## `KeygameInputs()` Default Constructor
Use the default constructor with all the hardcoded pins. This is likely the only one you will have to use, unless you redesign the keygame hardware

## `KeygameInputs(const int shiftLoad, const int paddle)` SPI Constructor
Use SPI to drive the keygame buttons. In order to use this, you will need to redesign the hardware. Otherwise, use the default constructor

## `KeygameInputs(const int shiftLoad, const int data, const int clk, const int paddle)` Bitbang Constructor
Use bitbang to drive the keygame buttons. You won't need to use this unless you redesign the hardware. Otherwise, use the default constructor

# `KeygameInputs` Example Code
```C++
#include <Arduino.h>
// Include the KeygameInputs library
#include <KeygameInputs.h>

// Define a KeygameInputs object using the default constructor
KeygameInputs inputs;

void setup() {
  // open the serial port at 9600 bps:
  Serial.begin(9600); 
}

void loop() {
  // Read the current position of the paddle and print it to serial
  Serial.println(inputs.readPaddle());

  // Check to see if the up button has been pressed
  if(inputs.upPressed()){
    Serial.println("Pressed up!");
  }

  // Check to see if the down button has been pressed
  if(inputs.downPressed()){
    Serial.println("Pressed down!");
  }

  // Check to see if the left button has been pressed
  if(inputs.leftPressed()){
    Serial.println("Pressed left!");
  }

  // Check to see if the right button has been pressed
  if(inputs.rightPressed()){
    Serial.println("Pressed right!");
  }

  // Check to see if the A button has been pressed
  if(inputs.aPressed()){
    Serial.println("Pressed A!");
  }

  // Check to see if the B button has been pressed
  if(inputs.bPressed()){
    Serial.println("Pressed B!");
  }
}
```

# Using `rawRead`, `pressed(const int button)`, and the `#define`s
This is a bit more advanced, so I have put it at the bottom. If you are using a speed critical application, these functions might be of use to you. `upPressed`, `downPressed`, etc all do a full read of the button shift register. This is slow (especially because it's bitbanged), as you need to do a full read for each button you check. Technically you don't need to do this, the state of all the buttons is in the shift register and you only need to do it once!

## Using `rawRead` and `#define`s
```C++
#include <Arduino.h>
// Include the KeygameInputs library
#include <KeygameInputs.h>

// Define a KeygameInputs object using the default constructor
KeygameInputs inputs;

void setup() {
  // open the serial port at 9600 bps:
  Serial.begin(9600); 
}

void loop(){
  // Read the shift register, only one time
  int value = inputs.rawRead();
  // Check if the up button was pressed
  if(value & KEYGAME_BTN_UP){
    Serial.println("Pressed up!");
  }
  // Check if the down button or left button was pressed
  if(value & (KEYGAME_BTN_DOWN | KEYGAME_BTN_LEFT)){
    Serial.println("Pressed down or left");
  }
}
```
## Using `checkPressed` and `#define`s
```C++
#include <Arduino.h>
// Include the KeygameInputs library
#include <KeygameInputs.h>

// Define a KeygameInputs object using the default constructor
KeygameInputs inputs;

void setup() {
  // open the serial port at 9600 bps:
  Serial.begin(9600); 
}

void loop(){
  // Read the shift register, only one time
  // Check if the up button was pressed
  if(inputs.checkPressed(KEYGAME_BTN_UP)){
    Serial.println("Pressed up!");
  }
  // Check if the down button or left button was pressed
  // This does another read of the button shift register
  if(inputs.checkPressed(KEYGAME_BTN_DOWN | KEYGAME_BTN_LEFT)){
    Serial.println("Pressed down or left");
  }
}
```

## All the `#define`s
```C++
#define KEYGAME_BTN_UP    0b1
#define KEYGAME_BTN_DOWN  0b10
#define KEYGAME_BTN_LEFT  0b100
#define KEYGAME_BTN_RIGHT 0b1000
#define KEYGAME_BTN_A     0b10000
#define KEYGAME_BTN_B     0b100000
```