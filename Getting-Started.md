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

Please note that every time that you want to change the task variables, you will need to recompile the Arduino code and upload it to the Arduino.


## Starting the Task

### Pre-Check + Testing

1. Sign into the computer in which you are running your behavior on
2. Open the “CoordinateCoolTermMonitor.stc” file and the “TaskCoolTermMonitor.stc” file if they are not already open. Please note if you're running two boxes with the same computer you will need to open two separate instances of CoolTerm. If CoolTerm is not installed, please install it from the following link: [CoolTerm](http://freeware.the-meiers.org/). If the .stc files are not downloaded, please download them from the following link: [CoolTerm Files](https://github.com/RajHarsor/Mouse-Push-Pull-Lever-Task/tree/main/CoolTerm%20Files).
3. Flip the switch to turn the Box on
4. On TaskCoolTermMonitor.stc, press the “Connect” button if it is not already connected. Likewise, on CoordinateCoolTermMonitor.stc, press the “Connect” button if it is not already connected. Make sure you are connected to the correct COM port.
5. In the TaskCoolTermMonitor.stc, it will ask what type of task you are running. Press "Send String" to send the task type. *Please note that Task Type 2 DOES NOT WORK*. For the stage please pick the appropriate stage. If you're running Task Design A, please pick stage 1. If you're running Task Design A, you will pick stage 1. If you're running Task Design B, you will pick stage 2, 3, or 4.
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
