# General Plan  
  
The Grabber uses two pneumatic cylinders to move the two arms left and right to close around a tote or recycling container. There will be a smaller cylinder with a spring that will release to allow the arms to be in an intermediate position, and there will be a larger pneumatic cylinder that will push and pull the other arm to allow for picking up totes oriented the wide way. This will require a double solenoid (for the large pneumatic cylinder) and a single solenoid (for the small, spring-loaded pneumatic cylinder).
### Secondary Goal  
Use two spinning wheels to pull in totes to the grabber.  

# Components necessary for coding  
* [Compressor](http://wpilib.screenstepslive.com/s/4485/m/13809/l/241865-operating-a-compressor-for-pneumatics) - Subsystem? It's very simple but we had it as a subsystem last year. Compressors this year do not require a manual start or stop feature. They automatically are run when we instantiate a solenoid.  
* PCM - While I don't think we need to code this, we need to set it up in the CAN online interface.
* Solenoids - We will need code to control the solenoids in the Grabber Subsystem class. We will also be using double solenoids.

### Secondary components   
* 2 motor controllers - Operates the wheels to pull in totes. We may want precise control on the width of the grabbers to make the wheels always in contact with the tote, but this may not be possible.  