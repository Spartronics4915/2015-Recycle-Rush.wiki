## What we are working on

1.  Getting the motor in one consistent spot
       *Using position-oriented controls
       *Learning how to use PID Loops.

2.  Moving the motor up/down at a consistent speed

3.  always up at the height of the tote
       * calculate distance traveled
       * know when to stop  

## Idea of a plan  
Push a button, goes to a set position.  

Controls:  
6 buttons to go to a set tote level. Keyboard?  
Precise control from a joystick.  
Make the lift operator able to strafe the robot to line it up.  

Ratchet system to keep the same level? Or PID?
  
calibrate command that sets each position based off of where it currently is physically.

## Overall Design

Metal rail in the middle of the robot with a grabber sliding up and down.

Grabber -> Cable -> Pulley -> Cable -> Winch

## Encoder for the winch

- Andymark model am2791 encoder and motor assembly
    - Encoder model [am2816a](http://www.andymark.com/product-p/am-2816a.htm)
    - Needs cable [am2993](http://www.andymark.com/product-p/am-2993.htm)
- PDP channel 11
- PWM docs: http://first.wpi.edu/FRC/roborio/release/docs/java/classedu_1_1wpi_1_1first_1_1wpilibj_1_1Talon.html
  
Camera to tell positioning  
Limit switches at each level (or at least the bottom and top) Arduino handled to get past dio?  
Potentiometer to measure distance  
Encoder to measure distance  

Talon SRX speed ramping  

## Commands  

Joystick: ElevatorFineTuning forward and back to move up and down.
Buttons: ElevatorJumpToPositionX - one for each of the 7 positions

## Methods  

**moveWithJoystick(Joystick)**

Accepts a Joystick, forward on the joystick will raise the elevator, backwards will lower the      elevator.


**moveElevator(double speed)**

## Checklist for using the elevator.
* Test to make sure values in the code are correct.
* Make sure control mode is set properly
* Test limit switches functionality.  
  
  
# Elevator test plan  
* Run ElevatorPositionCalibration button.  
* Run ElevatorFineTune (using the joystick)  
* Run ElevatorJumpToPosition (using the buttons on the smartDashboard)  
* Run ElevatorJumpToPosition (using the buttons on the joystick)