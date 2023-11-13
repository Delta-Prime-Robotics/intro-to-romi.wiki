[Original Romi Basic Robot Structure lesson from Team 2928](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiStructure/)

# Primary Robot Files

## Main.java
This file is the entry point for the robot code. We don't ever to modify this file.

## Robot.java
The robot class maintains the state of the robot and invokes corresponding methods in `RobotContainer`. As with `Main.java`, `Robot.java` rarely needs to be updated, and when it does, it will normally just call through to a method in `RobotContainer`.

## RobotContainer.java
For command-based robots like those used by Delta Prime, the `RobotContainer` class is where everything is pulled together. It declares the subsystems that make up the robot, defined the commands that can control the robot, and connect those commands to the operator interface (OI—a.k.a. joysticks & gamepads).

## Constants.java
The `Constants.java` file provides a centralized location for fixed values used by the robot. When troubleshooting robot wiring issues, it can be helpful to have these constants in one place rather than having to look though multiple files. 

Rather than relying strictly on the constant names to group them together, Delta Prime groups similar constants in static classes. For example, you'll see the constants for the USB ports on the laptop grouped in one static class, and the constants for the CAN bus IDs in another static class. Using static classes to organize constants is not covered by the Team 2928 labs, but you can see examples of it in the robot code from previous seasons.

## Subsystems & Commands
Subsystem and command classes are covered in future lessons.

# Lab 2
The second lab has you making modifications to the basic Romi code to get a better understanding of the structure of the robot project. These changes included in this lab are:
* Moving constants to the `Constants.java` file.
* Modifying the _DriveTrain_ class to change the distance units from inches to meters.
* Renaming the _Joystick_ variable.

**Tip**: When renaming the _Joystick_ variable, rather than typing the new name and fixing everywhere that it turns red, you can click on the variable name and press F2 (or right-click on the variable name and select Rename Symbol). This will rename the variable and everywhere that it's referenced. 