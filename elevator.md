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
  
Camera to tell positioning  
Limit switches at each level (or at least the bottom and top) Arduino handled to get past dio?  
Potentiometer to measure distance  
Encoder to measure distance  

Talon SRX speed ramping  


## Commands  

Joystick: ElevatorFineTuning forward and back to move up and down.
Buttons: ElevatorJumpToPositionX - one for each of the 7 positions

## Methods  

```java
moveTo(position) {
  
    loc = getCurrentPosition();
  
    pos = convertPosition(voltage/encoder);

    if loc - pos > 0 // We've above where we want to go
        lower(loc - pos);
    else if loc - pos < 0 // We're below
        raise(loc - pos);
    else
        return;
}  

calibrate command that sets each position based off of where it currently is physically.
