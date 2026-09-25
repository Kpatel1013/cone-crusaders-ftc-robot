# Cone Crusaders FTC Robot

Java control software for a mecanum-drive FIRST Tech Challenge robot, written in OnBot Java for **Team "The Cone Crusaders."** It covers driver control, a scripted autonomous routine, and camera-based localization with AprilTag markers.

The code drives a mecanum chassis, runs an arm and gripper that pick up and place cones, and reads AprilTags from a webcam so the driver can see where the robot is on the field. It was written for the Center Stage season.

This is the programming from a summer robotics internship. One person wrote the opmodes. A five-person team built the robot and, at the end of the internship, ran a live demo on a makeshift arena that imitated a real FIRST Tech Challenge match and used the same game principles. The robot was not entered in a competition.

## Overview

These OpModes are the programs that run on the robot during the demo, in the same roles a driver-controlled period and an autonomous period would have in a match:

- **Mecanum drive** translated from the gamepad sticks into independent power for four drive motors, with power normalization so a command cannot clip above full power.
- **Autonomous navigation** using encoder counts converted to inches, driving a scripted sequence of strafes, turns, and forward or backward moves to pick up and place cones.
- **Computer vision** through the FTC SDK's `AprilTagProcessor` and `VisionPortal`, streaming pose from a webcam: XYZ position, pitch, roll, yaw, range, bearing, and elevation.
- **Servo calibration** for tuning the arm and gripper on their own, before those positions are used in the full teleop and autonomous code.

## What each file does

- **`FirstLinearOpMode.java`** — TeleOp. The left stick drives and strafes, and the right stick turns. Bumpers move the arm. Triggers open and close the gripper. The motors brake when the sticks are released.
- **`AutoOpMode.Java`** — Autonomous. Target distances become encoder ticks (`COUNTS_PER_INCH`, from a 1497-count motor and 3.8-inch wheels, with no extra gear reduction). Each move uses `RUN_TO_POSITION` with a speed and a timeout, then the gripper opens or closes to place or grab a cone.
- **`AprilTag.java`** — Vision OpMode for checking AprilTag detection on its own. It uses the Center Stage tag library (`TAG_36h11`) on a 640x480 webcam named `Webcam 1`, and it prints each tag's id, name, and pose. The driver can pause and resume the camera stream from the gamepad.
- **`ServoTest.java`** — Arm and gripper only, with the arm position printed on the driver station, so those servos can be tuned without moving the drivetrain.

The autonomous opmode also prints AprilTag readings while the encoder moves run. The path itself is encoder distances, not vision-guided driving.

## Hardware names

These names have to match the robot configuration on the Driver Station.

| Config name | Device |
| --- | --- |
| `FLD`, `BLD`, `FRD`, `BRD` | Front-left, back-left, front-right, and back-right drive motors |
| `AM` | Arm servo |
| `GM` | Gripper servo |
| `Webcam 1` | Camera used for AprilTags |

## Op modes

On the Driver Station, under the group **The Cone Crusaders**:

| Op mode | Type | File |
| --- | --- | --- |
| Teleop | TeleOp | `FirstLinearOpMode.java` |
| Auto | Autonomous | `AutoOpMode.Java` |
| AprilTag | TeleOp | `AprilTag.java` |
| ServoTest | TeleOp | `ServoTest.java` |

## Tech stack

- **Language:** Java
- **Platform:** OnBot Java on the FTC Robot Controller
- **Framework:** [FTC Robot Controller SDK](https://github.com/FIRST-Tech-Challenge/FtcRobotController) (`com.qualcomm.robotcore`, `org.firstinspires.ftc.vision`)
- **Vision:** AprilTag detection (`AprilTagProcessor`, `VisionPortal`)

## Run it

These files are meant to be pasted into OnBot Java, not built as a desktop app.

1. Connect the Driver Station to the Control Hub.
2. Open OnBot Java and add each `.java` file. The class name has to match the file name.
3. In the robot configuration, name the motors, servos, and webcam as in the table above.
4. Build, then pick **Teleop**, **Auto**, **AprilTag**, or **ServoTest** and press Play.

`AutoOpMode.Java` uses a capital `.Java` extension. OnBot Java expects the file name to match the class `AutoOpMode`. One `encoderDrive(...)` call in that file is also missing a semicolon, so it will not compile until that line is closed.

## Limits

- The autonomous path is hard-coded. It does not replan, and it does not correct heading with a PID loop.
- AprilTag detection is wired up and printed during autonomous moves. It does not change the path while the robot is driving.
