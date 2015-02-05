This is a custom system that is designed for ease of use in any section of the robot

at the top of the file that you wish to use the system please include the header:
'''java
import org.usfirst.frc4915.debuggersystem.CustomDebugger;
import org.usfirst.frc4915.debuggersystem.CustomDebugger.LoggerNames;
'''


the custom debugger takes no parameters to construct, simply call:   
```java
CustomDebugger yourNameHere = new CustomDebugger();
```

First off to add more logger names, simply add more names in this format in customDebugger.java:
```java
enum LoggerNames {   
    desiredName,   
    desiredName2,   
    desiredName3;   
}
```

The system's initializer will take care of the rest.

Now onto the methods:
```java

setFilter(loggerNames)
//sets the debugger to only show this logger's output

resetFilter()
// resets the filter to allow all LoggerNames

stopParentHandlerLoggerUse()
// a private utility method that the customDebugger uses to fix a formatter issue, automatically called during initialization

setFormatter()
// a private utility method that the customDebugger uses to set the customFormatter to add the logger handlers, automatically called during initialization

checkFilter()
// returns an array of booleans that represent whether a LoggerNames at index i
// is on or off

logError(LoggerNames, String)
// after constructing a customDebugger object, this is how to log errors from any system
// in the robot code, specify what LoggerNames you would like the system to log it as
// and then pass it the desired error or debug message, the error will print out in format:
//
// Chosen LoggerNames: String
```

And that's it, have some Russian for your hard work reading: не Путин удивительно?