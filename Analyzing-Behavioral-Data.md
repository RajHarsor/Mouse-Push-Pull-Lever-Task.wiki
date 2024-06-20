## General

The output of behavioral data is dependent on the phase and also paradigm that is uploaded. In general, there will be two streams of data. One will be from the coordinate Teensy where you will get Coordinate Data. The other will be from the Behavior Teensy which will record all the other data (such as reaction time, trial number, ITI, etc.). Data is comma separated for both stream of data. _For the Visual Task, the column headers are below._ 

## Information Output

### Behavioral Information (from the behavior Teensy)

#### Stage 1

trial number, reaction time, symbol, Push/Pull/timeOut, correct/incorrect , correct/total trials, solenoid open time, push / pulls, ISI, //, holdTime, timeOutTime, punishmentTime, isiDelayLowerRange, isiDelayUpperRange

#### Stage 2-4

trial number, reaction time, symbol, Push/Pull/timeOut, correct/incorrect, correct/total trials, solenoid open time, ISI, // , plus percentage, lights vertical percentage, lights horizontal percentage, holdTime, timeOutTime, punishmentTime, isiDelayLowerRange, isiDelayUpperRange

### Coordinate Information (from the Coordinate Teensy)

X Coordinate, Y Coordinate, Time Elapsed Since Start (ms), Stage, Lick/No Lick

## MATLAB Scripts

Some MATLAB Scripts that I wrote for analysis can be found [here](https://github.com/RajHarsor/Mouse-Push-Pull-Lever-Task/tree/main/Analysis/MATLAB%20Behavior%20Only%20Analysis/Multi-Session%20Analysis). They are somewhat messy unfortunately and I didn't really have a chance to clean them up.
