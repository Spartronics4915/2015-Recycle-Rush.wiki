PDF of the physics of mecanum:  https://drive.google.com/file/d/0BwFMoVrNa1OtYlA3MEgzMWVOMmM/view?usp=sharing

January 24, 2015
Today we added the code for the motor controllers to work with the encoders. We also located the part used for connecting the motor controllers directly to the encoders to work with the code we wrote. The link to the Chief Delphi code that helped us write the code can be found here: http://www.chiefdelphi.com/forums/showthread.php?t=133445&highlight=encoders 

January 25, 2015
Today we added a command (MoveStraightGivenDistanceCommand) to move the robot forwards or backwards a set amount based on an input. This command uses the number of rotations and the circumference of the wheel to allow us to compute the distance using number of ticks on the encoder. We also created a test plan for the Talons next time we are using the chassis after the encoders are installed. The Talon manual can be found here: http://www.crosstheroadelectronics.com/Talon%20SRX%20Software%20Reference%20Manual.pdf 

[PDF of diagram](https://drive.google.com/file/d/0BwFMoVrNa1OtbWJwZmg3LWJLcjQ/view?usp=sharing)

Talon test plan
(all numbers indicate a section in the manual linked above)
* Test to make sure values in the code are correct (5)
* Check IDs and use the self check (2.4)
* Make sure control mode is set properly (3.6.4)
* Name motors (2.5)
* Test encoder command 
* Check encoder speed 
     * Velocity under quad encoder (5)
     * Check that feedback devices = quad encoder 
* Test positive and negative speeds for the encoder command
* Check encoder direction (7.4)
* Check that there are PID values (11)
* Document default PID values
* Power cycle robot and check to see if PID values remain constant (11.1)
* Update Talon firmware

Here is a link to an image of the direction that each motor should turn when traveling any direction. 
http://www.chiefdelphi.com/forums/attachment.php?attachmentid=18389&d=1424102667 