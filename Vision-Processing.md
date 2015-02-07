This page contains a record of our work plans and progress on implementing a vision system for our Recycle Rush robot.  This is our first year including a vision system so we will be gathering and documenting basic information about the cameras, configuration and software involved in running this sub-system.

[Vision processing whitepaper](http://www.chiefdelphi.com/media/papers/2620)

## WPI Libraries and information for cameras

[Here](https://wpilib.screenstepslive.com/s/4485/m/24194) is 2015's WPI information on vision processing (featuring the Axis camera).  
[Here](http://wpilib.screenstepslive.com/s/3120/m/8731) is 2014's WPI information on vision processing (also featuring the Axis camera). However, this link has more information into the actual code and processing methods.

The references above have not yet been updated for 2015 details.  They reference the AXIS camera which we are not currently using.

HOWEVER, there was a general update to the WPI libraries that has bug fixes and imaging improvements.  Please make sure to run updates in your eclipse environment to get the benefits listed at:
https://wpilib.screenstepslive.com/s/4485/m/13810/l/298314-2015-updates-changelog

## Comparison of Cameras

We need a basic understanding of the benefits and strengths of each camera in order to determine which tasks are best suited to each.  It may also be valuable to capture notes on the preferred configurations in order to achieve certain types of tasks.

### Microsoft Lifecam HD-3000 _(1 unit currently in our inventory + one on order)_

[Microsoft Lifecam HD-3000 Camera (am-3025)](http://www.andymark.com/product-p/am-3025.htm). 

The Microsoft camera is cheap (30.00) and is HD, giving us a higher quality vision.  The camera software allows you to use the camera from the USB port on your laptop.  You can take and view pictures and it stores them in a standard location on your drive.  Since it doesn't seem to provide a way to view pictures from a previous session, you may want to install another image viewer for this purpose.

[Windows camera software](http://www.microsoft.com/hardware/en-us/d/lifecam-hd-3000)


### Axis M1013 Camera _(1 unused unit currently in our inventory)_

[Axis M1013 Camera](http://www.andymark.com/product-p/am-0667.htm)

http://www.chiefdelphi.com/forums/showthread.php?p=1407749 - specifically calls out problems and possible rules violations with connecting Axis camera to the 1.5A ports.

### Birds-eye view cameras

### Other camera mentions

http://www.chiefdelphi.com/forums/showthread.php?p=1405211 - PS3 eye mentioned here

We need to determine our needs and select a birds-eye camera if our priorities demand it.

## Basic Vision System setup
Our near term goal is to a fundamental vision system in place for both cameras so that we are prepared to learn about usage of the vision system in the context of Recycle Rush.  We will have succeeded when drivers can see the input from one camera or the other and use that input to manual operate the prototype robot.

Useful links:

http://team358.org/files/programming/ControlSystem2015-2019/#usbcamera

https://code.google.com/p/frc2012-team3929/wiki/VisionCoding



### Common Setup and usage for any camera

- [] Use the following instructions to image each RoboRIO: [Imaging the RoboRio](https://github.com/Spartronics4915/2015-Recycle-Rush/wiki/Imaging-the-RoboRio)
- [] Create a "VisionBot" example project within your cloned Recycle Rush Git directory
- [] Create a sample robot program including the desire camera libraries. 
- [] Deploy a robot program including camera libraries to the RoboRIO (see camera specific setup below)
- [] View images streamed from the camera in attached driver station using the following instructions:
- [] Incrementally add support for new cameras to the robot program
- [] Push to your Git repository
- [] Send Pull request for inclusion in main repository

### Setup checklist for Axis M1013 Camera
Here is a picture and description of the configuration we are trying to achieve:
<TBD>

Teams have already used this camera with the new roboRio. Here is [team 2168's chiefdelphi post](http://www.chiefdelphi.com/forums/showthread.php?t=131905&highlight=USB+Camera) about it. They have a [well documented github page](https://github.com/Team2168/2168_Vision_Example) too.  

Note: DAP1522 = D-Link router 

- [] Still trying to locate instructions on where this camera should be powered from
- [] [Configuration of the connected camera](http://wpilib.screenstepslive.com/s/4485/m/24194/l/144985?data-resolve-url=true&data-manual-id=24194)

### Setup checklist for Microsoft Lifecam HD-3000
Here is a picture and description of the configuration we are trying to achieve:
<TBD>

Useful links:

http://www.chiefdelphi.com/forums/showthread.php?t=132509&highlight=lifecam+image+capture - refers to the Eclipse Java WPI simple vision example projects.  _Updates pending to increase frame rate next week_

The following instructions need verification.

- [] Plug the camera into either one of the USB ports on the RoboRIO.  
- [] Instructions for creating and compiling a sample project with basic image streaming capabilities
- [] Copy your library to the driver station and continue with deployment instructions above
- [] Try resetting the RoboRIO if your camera is not recognized.

## Software possibilities for Vision Targets

We need to choose image processing software in order to assist drivers or automate actions taken based on the data we gain from the cameras.  Since this is a critically important (we identified it as #1) priority for our team strategy and a new learning area for software developers and other team members, here is a proposed set of criteria to use for choosing a system:

* Prefer one solution that can be used for both cameras
* Prefer solutions that are widely used and well documented within the FRC and RoboRIO tool chain
* Prefer to reuse existing tested solutions where possible.  Invest our time in general learning and the unique needs of our robot.
* Prefer ease of achieving highest priority vision goals over flexibility (if it brings complexity) of reaching edge cases or capabilities thought to be needed in the future.
* Be cost conscious, but not necessarily tied to lowest cost.  We are budgeting a maximum of $xxx for this

### OpenCV - www.opencv.org/
* **Instructions for installing OpenCV for use in a laptop based project:**

We think this will be useful for development of image processing algorithms separate from the time when we have access to the robot.  Note: this requires that set the perspective (upper right buttons in Eclipse) to a standard Java project rather than a RobotDev project.

http://docs.opencv.org/trunk/doc/tutorials/introduction/java_eclipse/java_eclipse.html#java-eclipse

Sample projects that can be run this way are located at:
https://github.com/mdalton-spartronics/Test-OpenCV
eventually this may move over to the spartronics repository.  Note: the included project links to OpenCV installed exactly as above...I'm not entirely sure if you can just drop that on your system or if you will need to create a duplicate.

* **Instructions for installing OpenCV on the Robot so we can run image processing code there:**

Note that these instructions and the associated repository contain an OpenCV library configured specifically to run on the Roborio.  We must obtain this library and follow the instructions to place the library and example project on our robot controller.  We are likely to need the webserver address of our Robot which will be: roborio-9999.local or roborio-4915.local depending on which controller we have.

https://github.com/Team2168/2168_Vision_Example

* **Use of OpenCV from a Raspberry PI** 

Eventually we may find that our Roborio does not have sufficient capabilities to run our image processing.  At that point we may want to consider adding an extra processor to our system.

[Brief overview of using a separate Raspberry Pi to process images with OpenCV](https://programmaticponderings.wordpress.com/2013/02/09/opencv-and-cvblob-with-raspberry-pi/)


* General OpenCV Tutorials (many of these use C++):
[Introductory installation info and samples](http://docs.opencv.org/doc/tutorials/introduction/table_of_content_introduction/table_of_content_introduction.html)

* Useful Links:

http://docs.opencv.org/trunk/doc/tutorials/introduction/java_eclipse/java_eclipse.html#java-eclipse


### Matlab's Image Processing Toolbox - www.mathworks.com/products/image/

This package can be used for calculations leading to the generation of instructions for the Robot to take action based on the results of our image processing.

### Roborealm - www.roborealm.com/  (not currently exploring this option)
* (we have 5 free licenses if we want to use it)
* Kawin to investigate and report back on 1/14
* [Smart Dashboard installation for use of Roborealm] (http://wpilib.screenstepslive.com/s/4485/m/26401/l/255428-viewing-the-roborealm-output-in-smartdashboard)
* [How to use Roborealm with Axis Camera] (http://forums.usfirst.org/showthread.php?21321-How-to-use-roborealm)

### NI Vision - www.ni.com/vision/ (not currently exploring this option)

This system requires the use of LabView software or at least all easily located examples refer to it.  As such we are looking at other options since we don't use LabView.

## Troubleshooting

Problems with the basic camera function
* http://www.chiefdelphi.com/forums/showthread.php?t=132432&highlight=CameraServer
* http://www.chiefdelphi.com/forums/attachment.php?attachmentid=17782&d=1420782395 (turn on the Camera HW in default view)

Info about getting broken pipe errors.  This suggests we need to use a 32-bit JDK
 * http://www.chiefdelphi.com/forums/showthread.php?t=133401&highlight=CameraServer

Other team's experiencing problems after upgrading the WPI libraries on 1/24
* http://www.chiefdelphi.com/forums/showthread.php?t=132982&highlight=USB+Camera


## Prioritized tasks for vision processing in Recycle Rush (TBD)

Useful links:

[Description of the Field Management System and bandwidth constraints](http://wpilib.screenstepslive.com/s/4485/m/24193/l/291972-fms-whitepaper)

[Interesting video on image processing with NIVision and Axis camera]
(https://www.youtube.com/watch?v=AkEdmYjPEOU)

[General image processing guidance from The Saints]
(https://www.saintsrobotics.com/resources/programming-guide/)

[Brief overview of robot or laptop based image processing] (https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=8&cad=rja&uact=8&sqi=2&ved=0CFUQFjAH&url=https%3A%2F%2Fcode.google.com%2Fp%2Ffrc2012-team3929%2Fwiki%2FVisionCoding&ei=7BK2VKuUGsr3yQT5poLoCg&usg=AFQjCNEqPAg3-17O7OGZuyGQf2JvwdVx8Q&sig2=oYpR4gAnTBr0E8dwC7I4KA)


### Task Example
* Description
* References to known approaches
* Preferred camera location
* Preferred camera
* How would the driver control or activate it?
* What image processing algorithms would we need to use or write?
* Test strategy
    1. What do we need to test?
    1. What field components or other resources do we need for simulation validation? ie. do we need some of the red and blue carpet to evaluate contrast?  
    1. Do we need a curtain of some sort to obstruct the driver's view?

#Using more than one camera:
Found this link on CD about this: http://www.chiefdelphi.com/forums/showthread.php?t=133559&highlight=2+cameras+roborio

Thread with example code: http://www.chiefdelphi.com/forums/showthread.php?t=133771

Also could be helpful: https://github.com/Merfoo/MultiCamera

And this: http://www.chiefdelphi.com/forums/showthread.php?t=133939&highlight=2+cameras+roborio+java

#Distance:
Found this link on reddit giving an equation to find the distance to a tote! http://www.reddit.com/r/FRC/comments/2tt5yj/distance_equation_for_vision_in_autonomous_with/

#Top view camera
Download the camera viewer here: http://www.bustatech.com/wp-content/uploads/files/WebcamViewer%20V1.0.zip
Download the "always on top" program here: http://app.box.com/shared/4ej5cqoekj
To use the camera viewer, simply open the app from the zip file, select the camera in the top right, and hit connect.
To use the always on top program, open the app from the zip, select the window you want to keep on top, and hit Ctrl +Space. To remove it from the top, hit Ctrl+Space again.

#Note: 
Concerning the issue with the driver station and not being able to display and image. I got it to work by using the intermediate vision instead of the simple vision example. I then edited the code to remove the extras that we would not be using (the intermediate vision comes with some stuff about image processing).