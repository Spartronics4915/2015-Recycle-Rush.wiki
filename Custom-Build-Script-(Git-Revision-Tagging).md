## What?

In a nutshell, we've changed the way jar files are compiled so that they include the current git version.

## Why?

This is a huge step up from our previous system – manual versioning. Hope and pray people remember to let us know what version of code the robot is running, because if we don't know, it's a disaster.

## How?

We added about 6 lines of code to our build.xml file. In addition, 2 small property changes need to be made to the internal WPI build script, so we copied the entire contents to a new file and simply included that instead of the original.

The general gist of it is an added `<exec>` call to `git describe --tags` at the start of the script. Then, we store that in a variable and echo it as a custom manifest property. This ensures that every jar created is tagged with the latest code revision automatically.