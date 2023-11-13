[Original Romi Basic Robot Structure lesson from Team 2928](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiStructure/)

# Main.java
This file is the entry point for the robot code. There is no need to ever modify this file.

# Robot.java
The robot class maintains the state of the robot and invokes corresponding methods in `RobotContainer`. As with `Main.java`, `Robot.java` rarely needs to be updated, and when it does, it will normally just call through to a method in `RobotContainer`.

# RobotContainer.java
For command-based robots like those used by Delta Prime, the `RobotContainer` class is where everything is pulled together. It declares the subsystems that make up the robot, defined the commands that can control the robot, and connect those commands to the operator interface (OI—a.k.a. joysticks & gamepads).
 