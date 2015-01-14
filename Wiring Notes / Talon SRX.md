### Talon SRX motor controller  
Some great resources for its specs/wiring:  
[Technical specs (Vex Robotics)](http://content.vexrobotics.com/vexpro/pdf/Victor-SP-Talon-SRX-Info-Sheet-20140819.pdf)  
[User's guide (Cross the Road Electronics)] (http://www.crosstheroadelectronics.com/Talon%20SRX%20User's%20Guide.pdf) - pay special attention to this one, particularly section 1.3.3  
  
This year, our electronics system will be heavily oriented towards PWM connections, rather than CAN. However, this means wiring the Talon SRX a little differently than specified by WPI, as it's mostly set up for CAN wiring. Through the process of wiring, at the point of adding in the motor controllers (in the WPI guide, the Talon SR is used), supplement the listed directions with the following derived from the specs above:  
       
* Connect the ground (green) and signal (yellow) PWM wires to the outer edges of a 3-pin PWM plug (this will require either splicing the desired wires onto an existing PWM cable, or assembling PWM casings at the ends of each set of wires)  
* Note that only two of the four wires will be used - electrically isolate the remaining two to avoid confusion/interference    
* Pay close attention to the gender of these connectors (female preferable for this assembly)  
* When connecting with the RoboRio, be sure that the signal wire is on the inside of the controller, and the ground on the outside (extension cords may be used)

  
### Other notes regarding electrical  
* Always be sure to check the voltage and polarity of important connections (such as to the RoboRio) before connecting  
- Do not leave new wiring unattended  
- Check for smoke or odd smells periodically by turning on the completed circuits  
- Check all connections for exposed wire, melted wire coatings, and anything else suspicious  
- Always turn off systems before altering connections  
- Keep work areas clear of scraps and tools
 
