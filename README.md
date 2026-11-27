# Cone Crusaders FTC Robot

[![Java](https://img.shields.io/badge/Java-OnBot-ED8B00?logo=openjdk&logoColor=white)](https://docs.oracle.com/javase/)
[![FTC](https://img.shields.io/badge/FIRST-Tech%20Challenge-0066B3)](https://www.firstinspires.org/robotics/ftc)
[![SDK](https://img.shields.io/badge/FTC-Robot%20Controller%20SDK-00A651)](https://github.com/FIRST-Tech-Challenge/FtcRobotController)
[![Vision](https://img.shields.io/badge/Vision-AprilTag-5C2D91)](https://docs.wpilib.org/en/stable/docs/software/vision-processing/apriltag/apriltag-intro.html)

Java control software for a mecanum-drive **FIRST Tech Challenge** robot, written in OnBot Java for Team **“The Cone Crusaders.”** Driver control, a scripted autonomous routine, and AprilTag vision — built during a summer robotics internship and shown in a live demo match.

## Table of Contents

- [Features](#features)
- [Tech & Keywords](#tech--keywords)
- [Contributors](#contributors)
- [Overview](#overview)
- [Visuals & Demos](#visuals--demos)
- [Installation & Usage](#installation--usage)
- [Outcome](#outcome)
- [Reflections](#reflections)
- [Next Steps](#next-steps)
- [License](#license)
- [Citations](#citations)

## Features

- Mecanum TeleOp from gamepad sticks (drive, strafe, turn) with power normalization
- Arm and gripper control for picking up and placing cones
- Scripted autonomous path using encoder counts converted to inches
- AprilTag vision via the FTC SDK (`AprilTagProcessor` + `VisionPortal`)
- Standalone servo-tuning OpMode so arm/gripper can be calibrated without the drivetrain
- Driver Station group **The Cone Crusaders** with TeleOp, Auto, AprilTag, and ServoTest

## Tech & Keywords

`Java` · `OnBot Java` · `FTC Robot Controller SDK` · `Mecanum drive` · `LinearOpMode` · `Encoders` · `AprilTag` · `VisionPortal` · `Servos` · `Center Stage` · `FIRST Tech Challenge`

## Contributors

| Name | Role |
| ---- | ---- |
| Keshav Patel | Solo programming — TeleOp, autonomous, AprilTag vision, and servo test OpModes |
| Cone Crusaders team (5) | Robot build and end-of-internship live demo on a makeshift FTC-style arena |

The robot was **not** entered in an official competition; the internship closed with a demo that used the same game principles as a real match.

## Overview

This project is the **brain of a small competition-style robot**: joysticks make it drive, a short autonomous routine grabs and places cones, and a webcam reads AprilTag markers so you can see where the robot is on the field.

In simple terms:

1. Drivers pick an OpMode on the Driver Station (TeleOp, Auto, AprilTag, or ServoTest).
2. In TeleOp, sticks move the mecanum chassis; bumpers and triggers run the arm and gripper.
3. In Auto, the robot follows a hard-coded sequence of encoder moves to pick up and place cones.
4. AprilTag mode (and telemetry during Auto) shows tag id and pose from the webcam.
5. ServoTest lets you dial arm and gripper positions before using them in the full routines.

Under the hood it runs on the **FTC Robot Controller** in OnBot Java: four drive motors, two servos, and a 640×480 webcam named `Webcam 1`, written for the **Center Stage** season tag library.

## Visuals & Demos

### System layout

```
Driver Station / Gamepad
  → Control Hub (OnBot Java OpModes)
       → Mecanum motors (FLD, BLD, FRD, BRD)
       → Arm servo (AM) + Gripper servo (GM)
       → Webcam 1 → AprilTagProcessor / VisionPortal
            → Telemetry (id, XYZ, yaw, range, …)
```

| Path | Responsibility |
| ---- | -------------- |
| `FirstLinearOpMode.java` | TeleOp drive + arm + gripper |
| `AutoOpMode.Java` | Encoder-based autonomous cone sequence |
| `AprilTag.java` | Standalone AprilTag detection / telemetry |
| `ServoTest.java` | Arm and gripper calibration only |

### Demo photos

If you have photos or a short clip from the internship arena demo (robot on the field, Driver Station, cone pick/place), drop them in `docs/screenshots/` and link them here—for example:

```markdown
![TeleOp on the demo field](docs/screenshots/teleop-demo.jpg)
*Caption: Driver running TeleOp on the makeshift Center Stage–style arena.*
```

*(Add your own clear photos when you have them—assignment reviewers look for visual evidence of a moving robot.)*

## Installation & Usage

### Prerequisites

- FTC Control Hub / Robot Controller with OnBot Java
- Driver Station app paired to the hub
- Robot configured with the hardware names below
- Webcam configured as `Webcam 1` for AprilTag OpModes

### Hardware names

These names must match the robot configuration on the Driver Station.

| Config name | Device |
| ----------- | ------ |
| `FLD`, `BLD`, `FRD`, `BRD` | Front-left, back-left, front-right, back-right drive motors |
| `AM` | Arm servo |
| `GM` | Gripper servo |
| `Webcam 1` | Camera used for AprilTags |

### How to install and run

These files are meant to be pasted into **OnBot Java**, not built as a desktop app.

1. Connect the Driver Station to the Control Hub.
2. Open OnBot Java and add each `.java` file. The class name must match the file name.
3. In the robot configuration, name the motors, servos, and webcam as in the table above.
4. Build, then pick an OpMode under group **The Cone Crusaders** and press **Play**.

| Op mode | Type | File |
| ------- | ---- | ---- |
| Teleop | TeleOp | `FirstLinearOpMode.java` |
| Auto | Autonomous | `AutoOpMode.Java` |
| AprilTag | TeleOp | `AprilTag.java` |
| ServoTest | TeleOp | `ServoTest.java` |

### How to use

**TeleOp**

- Left stick: drive and strafe  
- Right stick: turn  
- Bumpers: arm  
- Triggers: open / close gripper  
- Motors brake when sticks are released  

**Autonomous**

- Target distances become encoder ticks (`COUNTS_PER_INCH` from a 1497-count motor and 3.8-inch wheels).
- Each move uses `RUN_TO_POSITION` with a speed and timeout; the gripper opens or closes to place or grab a cone.
- AprilTag readings can print during moves; the path itself is encoder distances, not vision-guided driving.

**AprilTag**

- Uses the Center Stage tag library (`TAG_36h11`) at 640×480.
- Prints each tag’s id, name, and pose; gamepad can pause / resume the camera stream.

**ServoTest**

- Arm and gripper only, with arm position on the Driver Station, for tuning without the drivetrain.

### Notes before first build

- `AutoOpMode.Java` uses a capital `.Java` extension; OnBot Java still expects the class name `AutoOpMode`.
- One `encoderDrive(...)` call in that file may be missing a semicolon—close that line so Auto compiles.

## Outcome

- Working TeleOp for a full mecanum + arm + gripper robot
- A demo-ready autonomous sequence for cone pick-and-place
- AprilTag telemetry so drivers can verify camera pose on the field
- Internship deliverable: software for a five-person build team’s live FTC-style demo

## Reflections

**Encoders first, vision second.** Autonomous driving used measured inches via encoder ticks so the demo path was predictable on a known arena. AprilTags were wired for localization feedback, not closed-loop path correction—honest about what guided the robot.

**Separate test OpModes.** ServoTest and AprilTag as their own programs made hardware bring-up safer: tune the arm without the chassis moving, and prove the camera before trusting Auto telemetry.

**OnBot Java tradeoffs.** Fast iteration on the Control Hub without a full Android Studio project. The cost is less desktop tooling and careful attention to config names and file/class matching.

**Team context.** One programmer, five builders, one demo—not a scored competition entry. The code is scoped to what the internship demo needed: drive, place cones, and show vision.

## Next Steps

Ideas if the project were extended:

- Close the loop: use AprilTag pose to correct autonomous heading or stop distance
- Add a simple PID for strafe / turn consistency across battery levels
- Fix the Auto compile nits and rename `AutoOpMode.Java` → `AutoOpMode.java`
- Record a 1+ minute demo video (TeleOp + Auto) for this README
- Port into a full FtcRobotController Android Studio project for versioned builds

**Call to action:** Feedback and ideas are welcome. Open a [GitHub issue](https://github.com/Kpatel1013/cone-crusaders-ftc-robot/issues) on this repo, or connect on [LinkedIn](https://www.linkedin.com/in/keshavpatel13) if you’d like to discuss the design.

To conclude — thanks for reading. If you’ve run FTC OnBot Java or mecanum autos before, I’d love to hear what you’d change first.

## License

Personal / portfolio project from a robotics internship. All rights reserved unless a license file is added later.

## Citations

- [FIRST Tech Challenge](https://www.firstinspires.org/robotics/ftc) — program and game context (Center Stage)
- [FTC Robot Controller SDK](https://github.com/FIRST-Tech-Challenge/FtcRobotController) — OpMode APIs, hardware map, vision
- [AprilTag](https://april.eecs.umich.edu/software/apriltag) — visual fiducial markers used via the FTC vision stack
- Qualcomm Robot Core / FTC vision packages (`com.qualcomm.robotcore`, `org.firstinspires.ftc.vision`)
