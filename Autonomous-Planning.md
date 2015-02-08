Strategies:  

Move into the auto zone -  
* Left: Start in Far zone, and move towards the auto zone. No step involved.  
* Center: Start in far zone, and move towards auto zone. May have tilted platform.  
* Right: Start in far, move to auto. Has a complete platform to get over.  

  
Move into auto with recycling container -  
* Left: Start in far zone, grabber around the container. Close grabber. Lift elevator. Drive backwards toward auto zone. No platform.  
* Center: Start in far zone, grabber around the container.  Close grabber. Lift elevator. Drive backwards toward auto zone. May have tilted platform. Then in teleop, can drive the container and place it on the scoring platform for storage.  
* Right: Start in far zone, grabber around the container.  Close grabber. Lift elevator. Drive backwards toward auto zone. Has complete platform. Then in teleop, can drive the container and place it on the scoring platform for storage. 

  
Move into auto with tote - Same as recycling container but may want to stop closer to the step to stack them for coopertition.  

  
Perfect Auto Team -  
* Robot that carries one recycling container from the Right position.  
* Robot that carries the center and the left recycling containers to the auto zone.  
* Robot in line with each tote to stack and move the tote stack to the auto zone.  

#Multiple Autonomous Programs
CD thread: http://www.chiefdelphi.com/forums/showthread.php?t=132592&highlight=autonomous

#UPDATE 1/31
The following has been decided:
- Multiple autonomous programs will be used. There will be 3 basic programs:
     - Move robot into auto zone (4pts.)
     - Move robot and tote into auto zone, then get out of the way (10pts.)
     - Move robot and container into auto zone, then get out of the way (12pts.)
- If time and testing permits, a fourth program will be made. This will pick up a container, drop it in the autozone, then go back and get another container and place it in the auto zone.
- Vision processing will NOT be used in autonomous.

Reasoning behind these decisions:
- Multiple autonomous programs will add flexibility to our robot.
- Making a stack, of any kind, will simply take to much time with the grabber we designed.
- Vision processing, although nice, did not seem worth while given our strategies. None of these need it, and adding for little extra functionality is a waste of time.