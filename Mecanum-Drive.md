PDF of the physics of mecanum:  https://drive.google.com/file/d/0BwFMoVrNa1OtYlA3MEgzMWVOMmM/view?usp=sharing

January 24, 2015
Today we added the code for the motor controllers to work with the encoders. We also located the part used for connecting the motor controllers directly to the encoders to work with the code we wrote. The link to the Chief Delphi code that helped us write the code can be found here: http://www.chiefdelphi.com/forums/showthread.php?t=133445&highlight=encoders 

January 25, 2015
Today we added a command (MoveStraightGivenDistanceCommand) to move the robot forwards or backwards a set amount based on an input. This command uses the number of rotations and the circumference of the wheel to allow us to compute the distance using number of ticks on the encoder. We also created a test plan for the Talons next time we are using the chassis after the encoders are installed. The Talon manual can be found here: http://www.crosstheroadelectronics.com/Talon%20SRX%20Software%20Reference%20Manual.pdf 

[PDF of diagram](https://drive.google.com/file/d/0BwFMoVrNa1OtbWJwZmg3LWJLcjQ/view?usp=sharing)