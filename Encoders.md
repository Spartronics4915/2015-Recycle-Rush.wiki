An encoder is a sensor which detects motion through digital impulses, as opposed to a potentiometer, which reports through an analog channel.   
  
There are encoders that operate absolutely (absolute encoders) and encoders that operate incrementally. Absolute encoders will tell you the absolute position of its shaft generally with an analog or serial output. Incremental encoders output raw pulses at a rate proportional to the speed of the axle shaft.   
  
The most common type of encoder used is known as a _quadrature encoder_, a type of the incremental variety that uses two digital inputs and has 4, or some multiple of 4, state changes per rotation of a shaft. A simple quadrature encoder has one pin at "zero" when the angle is between 0 and 180, and "one" when between 180 and 360. The other has "one" when the angle is between 90 and 270, "zero" otherwise. What's great about this setup is that (for motion in a constant direction), the order of ups and downs tells you which direction the rotation is going, as the rate of transitions gives you rotational speed. 

PDF of the physics of mecanum:  https://drive.google.com/file/d/0BwFMoVrNa1OtYlA3MEgzMWVOMmM/view?usp=sharing