# Introduction

The Romi is a robot sold by [Pololu](https://www.pololu.com/product/4022) that allows teams to practice coding on a much smaller platform than the typical FRC robot. This means coders can write & test code without being limited to time at the build space or locations large enough to accommodate a full-sized robot. Of course, the team still needs access to the actual robot for testing the code for season-specific subsystems.

Delta Prime has some team Romis, but if you're interested in purchasing your own, note the Pololu offers a kit specific for FRC. The primary difference is that the FRC version only comes in red but it _does not_ require soldering. We also recommend getting a second [Romi Caster kit](https://www.pololu.com/product/3532). You will also need a Raspberry Pi and an SD card as described in the [WPILib documentation](https://docs.wpilib.org/en/stable/docs/romi-robot/hardware.html).

There are many helpful resources for getting started with the Romi. 
* The [Pololu website](https://www.pololu.com/product/4022) describes the Romi in detail. Note that this is a general purpose robot that has been adapted for use with WPILib, so not all of the information here is necessary for using the robot in an FRC context. But if you're interested in the gory details, check it out!
* The [Getting Started with Romi](https://docs.wpilib.org/en/stable/docs/romi-robot/index.html) section of the WPILib documentation discusses how to set up a Romi for use with WPILib. There still seems to be active additions being made to this area of the WPILib docs, so check periodically to see what's new.
* [Team 2928](https://2928-frc-programmer-training.readthedocs.io/en/latest/) has great documentation about [robot programming in general](https://2928-frc-programmer-training.readthedocs.io/en/latest/Programming/introProgramming/) as well as an [intro to programming using Romi](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiSCIndex/). 
* GitHub user czbeatty created a general [into to programming](https://github.com/czbeatty/FRC-Romi-Programming-Course) course using the Romi platform.
* Information about a Thinkscape course that offers an introduction to programming using Romi can be found [here](https://www.firstinspires.org/robotics/frc/blog/2021-skill-building-update-intro-to-programming-module).

In addition to the Romi, you will need
1. **A coding computer**. If not using one of the team laptops, you will need to [set up the development environment on your computer](https://docs.wpilib.org/en/latest/docs/zero-to-robot/step-2/index.html). 
2. A basic understanding of how to use WPILib VS Code from one of the other members of the coding team
3. **A joystick and/or gamepad**. For competitions, the team normally uses a [Logitech G Extreme 3D Pro](https://www.amazon.com/Logitech-Joystick-Programmable-Weighted-Rapid-fire) flight joystick and a [Logitech F310](https://www.amazon.com/Logitech-940-000110-Gamepad-F310) wired gamepad. While not legal for competitions, the [Logitech F710](https://www.amazon.com/Logitech-Wireless-Nano-Receiver-Controller-Vibration) _wireless_ gamepad is much easier when working with a Romi.

# Romi Programming Lesson Code & Notes
The 2928 site is an excellent resource, however we ran into a few issues following their labs. This wiki will build on those labs (with links to the originals) and the Examples folder will have final code that you can reference if you run into issues. 

See the side bar for links to wiki pages for the different lessons.

# Quick Tips
* If you are new to programming, we recommend you check out the [Programming](https://2928-frc-programmer-training.readthedocs.io/en/latest/Programming/introProgramming/) section of Team 2928's site, which in turn heavily references the [Java Tutorial](https://www.w3schools.com/java/default.asp) on W3Schools. 
* The convention is to consider the side of the Romi with the Raspberry Pi's USB ports the "front" of the robot.
* When you're looking to do something more advanced, you can install Photon Vision on a Romi by referencing [this link](https://2928-frc-programmer-training.readthedocs.io/en/latest/SoftwareInstall/visionSoftware/) from Team 2928, and [this link](https://docs.photonvision.org/en/latest/docs/getting-started/installation/sw_install/romi.html) from PhotonVision. We made add guides for that in the future.
