[Original Romi Example Code lesson from Team 2928](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiExample/)

# Lesson Overview
Note: Unlike RoboRio code, the Romi code actually runs on the coding computer and sends commands to the Romi over WiFi. So instead of deploying the code, you run it from the WPILib Simulator. 

The lab for this lesson involves creating the default Romi Reference project---as described in the WPILib [Programming Romi](https://docs.wpilib.org/en/stable/docs/romi-robot/programming-romi.html) page---and testing it out.

Review the description of the different project files in the [original Team 2928 lesson](https://2928-frc-programmer-training.readthedocs.io/en/latest/Romi/SC/romiExample/).

Notes for the lab:
1. Be sure to check **Enable Desktop Support**. If you forget this step, desktop support can be enabled later by editing the `build.gradle` file.
2. Start the Romi, and once it's running, connect the computer to the Romi's WiFi network (e.g. WPILibPi-####).
3. Launch the Simulator by pressing `F5` or selecting "Simulate Robot Code" from the WPILib Command Palette.
4. If this is the first time running the simulator with this project, drag the joystick from the **System Joysticks** window to the first slot (Joystick 0) in the **Joysticks** window. If the simulator doesn't recognize the controller, unplug it and plug it back in.
5. Check the **Joysticks** window to determine which axes correspond to the controls on the joystick/gamepad. The default Romi Reference project uses axis 1 for forward/reverse, and axis 2 for turning left/right. If necessary, stop the simulator and update the assigned axes in the `getArcadeDriveCommand` method of `RobotContainer.java`, and then restart the simulator.
6. Enable Teleop mode by selecting "Teleoperated" from the **Robot State** window.
7. You should be able to use the joystick or gamepad to drive the Romi.
8. Disable the Romi by selecting "Disabled" from the **Robot State** window. 
