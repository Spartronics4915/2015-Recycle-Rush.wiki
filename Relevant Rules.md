R3 The ROBOT must satisfy the following size constraints:  
    A. during a MATCH, the ROBOT height may not exceed 78 in.  
    B. the ROBOT must be able to be arranged into a TRANSPORT CONFIGURATION with dimensions which do not exceed 28
    in. wide, 42 in. long, and 78 in. tall.  

R49 Communication between the ROBOT and the OPERATOR CONSOLE is restricted as follows:  
A. Network Ports:  
1. TCP 1180: Camera data from the roboRIO to the Driver Station (DS) when the camera is connected the roboRIO via
USB, bi-directional.  
2. TCP 1735: SmartDashboard, bi-directional  
3. UDP 1130: Dashboard-to-ROBOT control data, uni-directional  
4. UDP 1140: ROBOT-to-Dashboard status data, uni-directional  
5. HTTP 80: Camera connected via switch on the ROBOT, bi-directional  
6. HTTP 443: Camera connected via switch on the ROBOT, bi-directional  
7. UDP/TCP 554: Real-Time Streaming Protocol for h.264 camera streaming, bi-directional  
8. UDP/TCP 5800-5810: Team Use, bi-directional  
Teams may use these ports as they wish if they do not employ them as outlined above (i.e. TCP 1180 can be used to pass data back and forth between the ROBOT and the DS if the Team chooses not to use the camera on USB).  
B. Bandwidth: no more than 7 Mbits/second. (Some venues may not support 7Mbits/Second.)
