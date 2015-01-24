# General Plan  
  
The Grabber uses two pneumatic cylinders to move the two arms left and right to close around a tote or recycling container. They plan to make it so that extended pneumatics widens the grip, and retracted pneumatics closes the grip. What we can do for electronics is to wire the two cylinders to the same port on the Pneumatics Control Module (PCM) so that activating that port activates both cylinders.  
### Secondary Goal  
Use two spinning wheels to pull in totes to the grabber.  

# Components necessary for coding  
* [Compressor](http://wpilib.screenstepslive.com/s/4485/m/13809/l/241865-operating-a-compressor-for-pneumatics) - Subsystem? It's very simple but we had it as a subsystem last year. Compressors this year do not require a manual start or stop feature. They automatically are run when we instantiate a solenoid.  
* PCM - While I don't think we need to code this, we need to set it up in the CAN online interface.
* Solenoids - We will need code to control the solenoids in the Grabber Subsystem class. We will also be using double solenoids.

### Secondary components   
* 2 motor controllers - Operates the wheels to pull in totes. We may want precise control on the width of the grabbers to make the wheels always in contact with the tote, but this may not be possible.  