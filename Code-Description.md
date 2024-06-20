## Behavioral Task Codes

### Coordinate Code

The coordinate code that goes on the coordinate teensy can be found [here](https://github.com/RajHarsor/Mouse-Push-Pull-Lever-Task/tree/main/Behavioral%20Code/Working%20Code/Arduino%20IDE%20Versions/CombinedCoordinateCode). The main code that is compiled and uploaded is the .ino file. The other files are libraries that are used in the main code.

#### Walking Through the Code

The first lines of the code are just libraries and functions that are compiled.
```c++
// Includes
#include <Arduino.h>
#include "parse_program.h"
#include "parse_inputs.h"
```

The next section defines the pins that areuse for the joystick and communication to the other Teensy.
```c++
// Define the pins for the joystick and communication to the other Teensy
#define REST_PIN 33
#define PUSH_PIN 34
#define PULL_OR_DOWN_PIN 35
#define LED_PIN 0
#define X_COORD A0
#define Y_COORD A1
```

The next section is are pins that are connected to the behavior Teensy that are used for communication. The behavior Teensy uses these pins to tell the coordinate Teensy what stage the mouse is in.
```c++
// Behavior Teensy Pins for Communicating
#define REST_STAGE_PIN 29
#define MOVEMENT_STAGE_PIN 30
#define REWARD_STAGE_PIN 31
#define ITI_STAGE_PIN 32
```

Self-explanatory, read the comments.
```c++
// Joystick Variables
unsigned int x; // Variable to store the value read from the X axis of the Joystick
unsigned int y; // Variable to store the value read from the Y axis of the Joystick
unsigned long long timestamp = millis(); // Variable to store the time at which the values were read
```

The setup for the lick sensor (which should be ideally replaced). A lot of it is copied from the example code. To learn more go to the library reference section on [this link](https://learn.adafruit.com/adafruit-mpr121-12-key-capacitive-touch-sensor-breakout-tutorial/wiring)
```c++
// Lick Sensor Set-Up
#include <Wire.h>
#include "Adafruit_MPR121.h"
#define LICK_SENSOR_PIN 1

#ifndef _BV
#define _BV(bit) (1 << (bit))
#endif

Adafruit_MPR121 cap = Adafruit_MPR121();
uint16_t currtouched = 0;
int i = 0;
```

The next part of the code is the setup function. During this phase the pins are initialized and the serial monitor is started. The serial monitor is used to communicate with the computer. Additionally, during this time, you will be asked to input the program type you want (push/pull or push/down) and also choose the threshold values for the joystick. After putting all the information in, the program will print out the information you put in so there is record of it. You can open up parse_program.cpp and parse_inputs.cpp to see how the program type and threshold values are parsed or if you need to parse more variables in the future.
```c++
void setup() {
    delay(1000); // Delay to make sure the Teensy is connected to the computer
    Serial.begin(115200);
    pinMode(REST_PIN, OUTPUT); // Sets the Rest pin as an output, tells the Behavior Teensy that when the joystick is in the rest position
    pinMode(PUSH_PIN, OUTPUT); // Sets the Push pin as an output, tells the Behavior Teensy that when the joystick is in the push position
    pinMode(PULL_OR_DOWN_PIN, OUTPUT); // Sets the pull/down pin as an output, tells the Behavior Teensy that when the joystick is in the either of these positions (depending on the program)
    while (!Serial) { // giving a delay to make sure the serial monitor is connected
        delay (10);
    }
    Serial.println("What type of Program is this?");
    Serial.println("Type 1 for a Push/Pull Program");
    Serial.println("Type 2 for a Push/Down Program");
    parseProgram(); // Function to parse the type of program
    parseInputs(); // Function to parse the threshold values depending on the program type
    Serial.print("Program Type: ");
    Serial.println(programType);
    Serial.print("Push Threshold: ");
    Serial.println(PUSH);
    Serial.print("Pull Threshold: ");
    Serial.println(PULL);
    Serial.print("Down Threshold: ");
    Serial.println(DOWN);
    Serial.print("Rest Lower Bound X: ");
    Serial.println(REST_LOWERBOUND_X);
    Serial.print("Rest Upper Bound X: ");
    Serial.println(REST_UPPERBOUND_X);
    Serial.print("Rest Lower Bound Y: ");
    Serial.println(REST_LOWERBOUND_Y);
    Serial.print("Rest Upper Bound Y: ");
    Serial.println(REST_UPPERBOUND_Y);
    delay(3000);
}
```

The next part of the code in the loop function is just timestamping and displaying the joystick values in the serial monitor.
```c++
void loop() {
    timestamp = millis(); // Stores the time at which the values were read
    x = analogRead(A0); // Replace with the pin connected to the joystick X axis
    y = map(analogRead(A1), 0, 1023, 1023, 0); // Replace with the pin connected to the joystick Y axis

    Serial.print(x); // Prints the X value
    Serial.print(" , ");
    Serial.print(y); // Prints the Y value
    Serial.print(" , ");
    Serial.print(timestamp); // Prints the time at which the values were read in milliseconds
    Serial.print(" , ");
```

The next part of the code is where the joystick decides what type of position its in. If it's in a certain position (decided by the thresholds that were put in), it will call that pin to be high while making sure all the other pins are low. This information is sent to the behavior Teensy so it knows when the mouse makes a movement. The code is broken up into a switch statement that is dependent on the program type that was put in. The first case is for the push/pull program and the second case is for the push/down program. The code is self-explanatory and the comments should help you understand what is going on.
```c++
switch (programType) {
        case 1: // Push/Pull Program
            if (x >= REST_LOWERBOUND_X && x <= REST_UPPERBOUND_X) // If the X value is within the rest bounds
            {
                writePins(REST_PIN); // Set the rest pin to high
            }
            else if (x >= PUSH) // If the X value is greater than the push threshold
            {
                writePins(PUSH_PIN); // Set the push pin to high
            }
            else if (x <= PULL) // If the X value is less than the pull threshold
            {
                writePins(PULL_OR_DOWN_PIN); // Set the pull/down pin to high
            }
            break;
        case 2: // Push/Down Program
            if (x >= REST_LOWERBOUND_X && x <= REST_UPPERBOUND_X && y >= REST_LOWERBOUND_Y && y <= REST_UPPERBOUND_Y) // If the X and Y values are within the rest bounds
            {
                writePins(REST_PIN); // Set the rest pin to high
            }
            else if (x >= PUSH) // If the X value is greater than the push threshold
            {
                writePins(PUSH_PIN); // Set the push pin to high
            }
            else if (y <= DOWN) // If the Y value is less than the down threshold
            {
                writePins(PULL_OR_DOWN_PIN); // Set the pull/down pin to high
            }
            break;
    }
```

The following part is printing the stage the mouse is currently in. The behavior teensy sends high/low signals to certain pins on the coordinate teensy to tell it what stage the mouse is in.
```c++
// Print the Current Stage
    if (digitalRead(REST_STAGE_PIN) == HIGH)
    {
        Serial.println("Stage 1: Rest ,");
    }
    else if(digitalRead(MOVEMENT_STAGE_PIN) == HIGH) {
        Serial.println("Stage 2: Movement ,");
    } else if (digitalRead(REWARD_STAGE_PIN) == HIGH) {
        Serial.println("Stage 3: Reward ,");
    } else if(digitalRead(ITI_STAGE_PIN) == HIGH) {
        Serial.println("Stage 4: ITI ,");
    } else {
        Serial.println("None/Error ,");
    }
```

The next part is printing the lick sensor status. If the mouse is licking, the lick sensor will send a high signal to the coordinate teensy. The coordinate teensy will then print out that the mouse is licking.
```c++
  // Print Lick Sensor Status
    currtouched = cap.touched();
  if ((currtouched & _BV(LICK_SENSOR_PIN))){ // Please note that "1" in _BV(1) is the pin number of the lick sensor...can be changed accordingly
    Serial.println(" Lick ;");
  } else {
    Serial.println(" No Lick ;");
  }
  delay(1);
}
```

The last part of the code is just a function that writes the pins to high or low. This function is called in the switch statement above. The function sets the pin that is passed in to high and all the other pins to low.
```c++
void writePins(int pin) // Function to set all pins to low at the beginning of each loop
{
    for(int i=REST_PIN; i<=PULL_OR_DOWN_PIN; i++) {
        if(i == pin) {
        digitalWrite(i, HIGH);
    } else {
        digitalWrite(i, LOW);
    }
    }
}
```

### Behavior Code
The behavior code that goes on the behavior teensy can be found [here](https://github.com/RajHarsor/Mouse-Push-Pull-Lever-Task/tree/main/Behavioral%20Code/Working%20Code/Arduino%20IDE%20Versions/BehaviorCode). The main code that is compiled and uploaded is the .ino file. The other files are libraries and dependencies that are used in the main code.

#### Walking Through the Code
TODO: Add the behavior code walkthrough

### The Two-Photon Coordinate + Behavior Code

The two-photon rig behavioral codes are pretty much the same as the main codes with a couple added "digitalHigh" and "digitalLow" functions to serve as reporter lines for the DAQ/ScanImage dataRecorded. An old version of the code that I used for the two-photon rig can be found [here](https://github.com/RajHarsor/Mouse-Push-Pull-Lever-Task/tree/main/Behavioral%20Code/Working%20Code/Arduino%20IDE%20Versions/RigBehaviorBoxCode). I highly recommend refactoring this code using the other codes listed above as reference.


