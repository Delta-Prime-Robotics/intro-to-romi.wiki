# Introduction

The Romi is a robot sold by [Pololu](https://www.pololu.com/product/4022) that allows teams to practice coding on a much smaller platform than the typical FRC robot. This means coders can write & test code without being limited to time at the build space or locations large enough to accommodate a full-sized robot. 

Delta Prime has some team Romis, but if you're interested in purchasing your own, note the Pololu offers a kit specific for FRC. The primary difference is that the FRC version only comes in red but it does not require soldering. We also recommend getting a second [Romi Caster kit](https://www.pololu.com/product/3532). You will also need a Raspberry Pi and SD card as described in the [WPILib documentation](https://docs.wpilib.org/en/stable/docs/romi-robot/hardware.html).

There are many helpful resources for getting started with the Romi. 
* The [Pololu website](https://www.pololu.com/product/4022) describes the Romi in detail. Note that this is a general purpose robot that has been adapted for use with WPILib, so not all of the information here is necessary for using the robot in an FRC context. But if you're interested in the gory details, check it out!
* The [Getting Started with Romi](https://docs.wpilib.org/en/stable/docs/romi-robot/index.html) section of the WPILib documentation discusses how to set up a Romi for use with WPILib. There still seems to be active additions being made to this area of the WPILib docs, so check periodically to see what's new.
* [Team 2928](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiDev/) has great documentation about robot programming in general as well as an intro to programming using Romi. 
* GitHub user czbeatty created a general [into to programming](https://github.com/czbeatty/FRC-Romi-Programming-Course) course using the Romi platform.
* Information about a Thinkscape course that offers an introduction to programming using Romi can be found [here](https://www.firstinspires.org/robotics/frc/blog/2021-skill-building-update-intro-to-programming-module).

# Romi Programming Lesson Code & Notes
The 2928 site is an excellent resource, however we ran into a few issues following their labs. This wiki will recap those labs (with links to the originals) and the Examples folder will have final code that you can reference if you run into issues. 
## Basic Lessons
- [Lesson 1-Romi Example Code](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiExample/)
- [Lesson 2-Basic Robot Structure](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiStructure/)
- [Lesson 3-Subsystems](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiSubsystems/)
- [Lesson 4-Commands](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiCommands/)
- [Lesson 5-Telemetry](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiTelemetry/)
- [Lesson 6-Kinematics and Odometry](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiOdometry/)
- [Lesson 7-Romi GPIO](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiGPIO/) There are no labs for this lesson.
## Robot Control Lessons
- [Lesson 8-Motion PID](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/Control/romiPID/)
- [Lesson 9-Motion Profiled PID](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/Control/romiProfiledPID/)
- [Lesson 10-System Identification](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/Control/romiSystemId/)
- [Lesson 11-Trajectory Following](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/Control/romiTrajectory/)
- [Lesson 12-State Space Controllers](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/Control/romiStateSpace/) 
## Vision Programming
- [Lesson 13-Vision Programming](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/Vision/romiBasicVision/)
- [Lesson 14-Image Processing](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/Vision/romiImageProcessing/)
- [Lesson 15-PID and Line Following](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/Vision/romiLineFollow/)


# Quick Tips
* The convention is to consider the side of the Romi with the Raspberry Pi's USB ports the "front" of the robot.
* When you're looking for something more advanced, you can [install Photon Vision on a Romi](https://2928-frc-programmer-training.readthedocs.io/en/latest/SoftwareInstall/visionSoftware/) and [Romi Installation](https://docs.photonvision.org/en/latest/docs/getting-started/installation/sw_install/romi.html).
 


