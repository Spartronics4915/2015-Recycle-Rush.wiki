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

## Overall Design

Metal rail in the middle of the robot with a grabber sliding up and down.

Grabber -> Cable -> Pulley -> Cable -> Winch

## Encoder for the winch

### Test encoder 1/24

- Andymark model am2791 encoder and motor assembly
    - Encoder model [am2816a](http://www.andymark.com/product-p/am-2816a.htm)
    - Needs cable [am2993](http://www.andymark.com/product-p/am-2993.htm)
- PDP channel 11
- PWM docs: http://first.wpi.edu/FRC/roborio/release/docs/java/classedu_1_1wpi_1_1first_1_1wpilibj_1_1Talon.html