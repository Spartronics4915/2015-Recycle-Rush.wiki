### Clone the repository ###
* Install git: https://help.github.com/articles/set-up-git/
 * You MUST use the command line client.  The GitHub Desktop client does not support multiple remotes, so it will not work with our forking workflow.
 * You can associate a different text editor with Git, so you don't have to learn VI: https://help.github.com/articles/associating-text-editors-with-git/
* Fork the 2015-Recycle-Rush repository (in the top-right corner of this page, click Fork)
* Clone your forked repository somewhere on your computer (and remember where it is!)
 * <code>git clone https://github.com/yourusername/2015-Recycle-Rush</code>
* Add the main Spartronics repo as a "remote" to the repository on your computer.
 * <code>git remote add spartronics https://github.com/Spartronics4915/2015-Recycle-Rush</code>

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

### Get the latest changes into your local repo ###
Before starting new changes to the repo, you should get the latest changes from the main Spartronics repo by pulling them into your local repo.

<code>git pull spartronics</code>

### Submit changes ###
To submit changes to the main Spartronics repo:
* First pull the latest changes from the main Spartronics repo into your local repo.
 * <code>git pull spartronics</code>
* Push your local changes to your forked repo.
 * <code>git push origin</code>
* Go to your forked repo on the GitHub website. You should see something like "This branch is 1 commit ahead of Spartronics4915:master". Click the "Pull Request" button to start your pull request.