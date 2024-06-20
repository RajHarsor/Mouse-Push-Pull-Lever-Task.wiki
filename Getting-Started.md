## General Layout of Behavioral Paradigm

### Task Design A

<div style="text-align:center;">

![Behavior Design A](https://github.com/RajHarsor/Mouse-Push-Pull-Lever-Task/assets/121781270/d7e75c85-585a-4780-a6c7-b2c04a62576f)

</div>

In Task Design A, the mouse is expected to hold the lever in the rest phase for a certain amount of time before the cue light turns on. Following the onset of the cue, the mouse can either make a push or a pull movement to be rewarded (within a certain amount of time). An ITI period follows before the next trial begins.

### Task Design B

<div style="text-align:center;">

![Behavior Design Task Design B](https://github.com/RajHarsor/Mouse-Push-Pull-Lever-Task/assets/121781270/5f3a2715-52af-4dbb-87ff-80f91199754e)

In Task Design A, there are two phases. Phase 1 follows the same rules and description as Task Design A. In phase two, there are two different stimuli that mice have to distinguish which cues their movement. A vertical bar of light on the light array indicates that the mouse must perform a push to be rewarded, while a horizontal bar of light on the light array indicates that the mouse must perform a pull to be rewarded.

</div>

## Editing the Task Variables

**Please note that every time that you want to change the task variables, you will need to recompile the Arduino code and upload it to the Arduino.**

### Editing Main Task Variables
To edit main task variables, you will need to navigate to the "parse_scripts.cpp" file and find the parseVisualStage function. Depending on the stage, you can edit the following variables:

Stage 1: holdTime, timeOutTime (RT Window), punishmentTime, isiDelayLowerRange, isiDelayUpperRange

Stage 2: holdTime, plusPercentage, lightsVerticalPercentage, lightsHorizontalPercentage, timeOutTime (RT Window), SOpenTime (Amount of time the solenoid is open for in ms if the mouse makes the correct movement), punishmentTime, isiDelayLowerRange, isiDelayUpperRange

Essentially you are looking for this block of code:

```cpp
 switch (visualStage) {
    case 1:
      holdTime = 50; // this is a dynamic variable in the code
      timeOutTime = 1000;
      punishmentTime = 0;
      isiDelayLowerRange = 250;
      isiDelayUpperRange = 300;
      break;
    case 2:
      holdTime = 250;
      plusPercentage = 50;
      lightsVerticalPercentage = 25;
      lightsHorizontalPercentage = 25;
      timeOutTime = 2000;
      SOpenTime = 52; // ~6 ul of water
      punishmentTime = 100;
      isiDelayLowerRange = 1600;
      isiDelayUpperRange = 2400;
      break;
  }
  ```

### Editing Water Reward Variables

#### Stage 1
```cpp
    if (decision == 1) {  // Push Equation
        if (ArrayCount1 == ArraySize or ArrayCount2 == ArraySize) {
        OpenTime = 22;
        delay(OpenTime);
        } else {
        //OpenTime = 104;
        OpenTime = ((-7.83 * (ArrayCount1 - ArrayCount2) / pow((ArrayCount1 + ArrayCount2), 2) - 18.44 * (ArrayCount1 - ArrayCount2) / (ArrayCount1 + ArrayCount2) + 48.28)) * 3;
        delay(OpenTime);
        }
        }

    if (decision == 2) {  // Pull Equation
        if (ArrayCount1 == ArraySize or ArrayCount2 == ArraySize) {
        OpenTime = 22;
        delay(OpenTime);
        } else {
        // OpenTime = 104;
        OpenTime = ((-7.83 * (ArrayCount1 - ArrayCount2) / pow((ArrayCount1 + ArrayCount2), 2) + 18.44 * (ArrayCount1 - ArrayCount2) / (ArrayCount1 + ArrayCount2) + 48.28)) * 3;
        delay(OpenTime);
        }
    }
```
For Stage 1, you might want to change the water multiplier or possibly change the water reward to fixed amount (for example, if you're doing blocking). To change this you will need navigate to the "solenoid_open_time.cpp" file and scroll down to line 59. A snippet of the code I'm referring to is above. You can then find the push and pull equations. The first if statement is for if the mouse has done 6 of the same movements in row. In this case, lets say the mouse did 6 pushes in a row, the mouse would be rewarded with the water equivalent of a 22 ms solenoid opening. The else statement utilizes the dynamic water system in order to reward the mouse based on the last 6 *correct* trials. To change the multiplier on this, you can change the last value in the OpenTime equation. In the snippet above the multiplier is "*3". You can change this to any value you want to follow a specific paradigm.

#### Stage 2
Since in stage 2, water is constant, you don't really need to worry about changing water stuff unless you want to add a RT modifier (faster the mouse moves the more water it gets). Unfortunately, this is not implemented in the current version of the code but has been implemented in previous versions. To look at examples of how to implement this, you can go to this [link](https://github.com/RajHarsor/Mouse-Push-Pull-Lever-Task/blob/main/Behavioral%20Code/Old%20Code/everythingscript_clean/src/the_everything_script.ino).

For example, in the link given on line 198, starting at case 3, you can see how the water reward is implemented. You can use this as a reference to implement this in the current version of the code.

```cpp
case 3:
    if (decision == 1 && lightDecision == 1) {
        float ratio = (float)reactionTime / (float)timeOutTime;
        SOpenTime1 = -37.5 * (ratio) + 55.75;
        correctSOpen(SOpenTime1);
    } else if (decision == 2 && lightDecision == 2) {
        float ratio = (float)reactionTime / (float)timeOutTime;
        SOpenTime1 = -37.5 * (ratio) + 55.75;
        correctSOpen(SOpenTime1);
    } else if ((decision == 1 || decision == 2) && lightDecision == 0) {
        float ratio = (float)reactionTime / (float)timeOutTime;
        SOpenTime1 = -37.5 * (ratio) + 55.75;
        correctSOpen(SOpenTime1);
    } else {
    decision = 0;
    }
    break;
```

### Light Array Variables

In the lab we have two different light arrays. A Treedix light array and a NeoPixel light array. These light arrays have different configurations due to their sizes. When uploading code, you need to make sure the correct configuration boolean is set, otherwise, the light array will look weird when the task is running.

To change the light array configuration, you will need to navigate to the "light_configs.cpp" file and find the following lines of code:

```cpp
bool lightTreedixLEDs = true;
```
If it is a Treedix light array, set the boolean to true. If it is a NeoPixel light array, set the boolean to false.


## Starting the Task

### Pre-Check + Testing

1. Sign into the computer in which you are running your behavior on
2. Open the “CoordinateCoolTermMonitor.stc” file and the “TaskCoolTermMonitor.stc” file if they are not already open. Please note if you're running two boxes with the same computer you will need to open two separate instances of CoolTerm. If CoolTerm is not installed, please install it from the following link: [CoolTerm](http://freeware.the-meiers.org/). If the .stc files are not downloaded, please download them from the following link: [CoolTerm Files](https://github.com/RajHarsor/Mouse-Push-Pull-Lever-Task/tree/main/CoolTerm%20Files).
3. Flip the switch to turn the Box on
4. On TaskCoolTermMonitor.stc, press the “Connect” button if it is not already connected. Likewise, on CoordinateCoolTermMonitor.stc, press the “Connect” button if it is not already connected. Make sure you are connected to the correct COM port.
5. In the TaskCoolTermMonitor.stc, it will ask what stage you are running. For the stage please pick the appropriate stage. If you're running Task Design A, please pick stage 1. If you're running Task Design B Phase 1, you will pick stage 1. If you're running Task Design B Phase 2, you will pick stage 2.
6. In the CoordinateCoolTermMonitor.stc, it will ask what type of program you are running (Push/Pull or Push/Down). Follow the instructions as noted by using the "Send String" button on that monitor and inputting responses.
7. After setting both of these up, the task will begin. Check to see if everything is working as intended. Otherwise, you might need to troubleshoot.

### Putting the Mouse

1. After Pre-testing and making sure everything is working, turn off the behavior box using the switch.
2. Start a new save file on the computer you are using to record the data. You can save directly to Box. For start a save file, you can press "Start Capture" on the CoolTerm Monitor. Navigate to the folder you want to save the file in. Type in the name of the file you want to save. General convention for the file name is mouseName_date_Coordinates or mouseName_date_Trials depending on data stream. Press "Save". Follow the same steps for the other data stream.
3. Put the mouse in the apparatus and head fix it.
4. Turn the behavior box back on.
5. Follow the prompts to start up the appropriate task on the CoolTerm Monitors as done in the Pre-Check + Testing Stage.

### Ending the Task

1. Turn off the behavior box using the switch.
2. Take the mouse out of the apparatus.
3. Press "Stop Capture" on the CoolTerm Monitors to stop recording data.
