### Notes on Talon SRX
Some great resources for its specs/wiring:  
[Technical specs (Vex Robotics)](http://content.vexrobotics.com/vexpro/pdf/Victor-SP-Talon-SRX-Info-Sheet-20140819.pdf)  
[User's guide (Cross the Road Electronics)] (http://www.crosstheroadelectronics.com/Talon%20SRX%20User's%20Guide.pdf) 
  
This year, our electronics system will be heavily oriented towards CAN, rather than PWM; this affects both the programming and wiring of the system.  
  
**Process:**
       
* Connect the CAN wires (green and yellow) attached between the Talons (we used four of our six, though more can be added) in a daisy chain between the PCM (which connects via CAN to the RoboRio) and the PDP   
* Attach the Talons' ground and V+ wires (12 gauge black and red wires, respectively) to the larger ports in the PDP
* Power on (verify that all connections are secure before doing so)    
* Connect to the 4915 network once made available on the classmate  
* **In your browser, access roborio-4915.local** (if prompted, password is _password_)  
* **Check to see that the Talons appear (with configuration, they should be identified as 10, 11, 12, 13**)  
* Check to see that all programs are up to date - found at C:\Users\Public\Public Documents\FRC (current version for the Talon SRX is 1.1, though listed as 1.01; 1.37 for the PDP; and 1.62 for the PCM)  
  
NOTE: The motors heat up substantially while run - be sure to keep wires away to avoid complications! 

 