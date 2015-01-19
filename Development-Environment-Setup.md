### Clone the repository ###
* Install git (choose one client)
 * Command-line client (https://help.github.com/articles/set-up-git/
 * GitHub UI client: https://mac.github.com/ or https://windows.github.com/
* Fork the 2015-Recycle-Rush repository (in the top-right corner of this page, click Fork)
* Clone your forked repository somewhere on your computer (and remember where it is!): https://github.com/yourusername/2015-Recycle-Rush

### Setup Eclipse ###
* Follow the WPILib instructions for Java: https://wpilib.screenstepslive.com/s/4485/m/13809/l/145002-installing-eclipse-c-java
 * When you get to "Starting Eclipse for the first time", choose the 2015-Recycle-Rush folder (wherever you cloned your repository) for the workspace
* Close and re-open Eclipse, choose the 2015-Recycle-Rush folder for the workspace
* Go to File -> New -> Project
* Expand "WPILib Robot Java Development", choose "Example Robot Java Project"
* Choose the "Getting Started" project under "Getting Started with Java". Click Finish.
* Delete the "Getting Started" project (it just helps configure Eclipse correctly): Right-click on "Getting Started" -> "Delete" and select "Delete project contents on disk".

### Import the MecanumDrive Project ###
* Go to File -> Import
* Expand "General", choose "Existing Projects into Workspace"
* For the root directory, click Browse, then click OK.
* Make sure MecanumDrive is selected, click Finish.

### Deploy the MecanumDrive Project ###
* Click the Problems tab at the bottom of Eclipse.  You should not see any "Errors" (red).  "Warnings" (yellow) are fine.
* Open Robot.java (MecanumDrive -> src -> org.usfirst.frc4915.MecanumDrive -> Robot.java). Double-click it to open it.
* Click the Run As button at the top of Eclipse (looks like a green Play button).
* Choose "WPILib Java Deploy" and click OK.
* In the Console tab at the bottom of Eclipse, the build will fail if you are not connected to the robot wifi.  But above "BUILD FAILED", if you see "Trying Target: roboRIO-4915.local", you have set up your project correctly!