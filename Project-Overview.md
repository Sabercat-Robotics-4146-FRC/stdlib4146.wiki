# stdlib4146
File structure and use overview.

## Assemblies
Assemblies are per-configured models of common FRC assemblies. Each "model" will has an update method and common high level interface api. These assemblies self-contain the assembly's state, sensors, motors, motor controllers and gearboxes. They keep track of the motor loads, voltages, current draw, and speeds wherever applicable. Some of these attributes are approximations that should be good enough for FRC applications. 

* `GearboxMotorGeneric.java` applies gearbox reductions to `MotorGroup`s and `DCMotor`s. Accounts for efficiency losses and speed and torque reductions.
* `ServoPOT.java` *Not a hobby-servo*, this is a `MotorGroup` or `DCMotor` with a potentiometer and per-configured feedback controller for position. The position feedback is based on degrees from `/Sensors/AdjustedPOT.java`.

## AssembliesSRX

This will a series of per-configured Assembly models that use TalonSRX. This will be a bulk of the library functionality. 

## DriveTrain
The DriveTrain is one of the most important assemblies in every FRC game. This will be one of the most functional areas of the library. 

* `DriveBase.java` generic configurable west coast drive base. There are tons of features planned for this class especially for autonomous purposes.
* `TractionControl.java` this is a highly experimental class that will use an accelerator and the drive base encoders to determine drive train slippage. We will then have motion controllers to correct this behavior by slowing down the wheels to regain traction. 

## Logging
These are used to log information back to the drivers station or dashboards. 

* `Logger.java` this class schedules logs as to not bog down the roborio and increase network efficiency. Has multiple levels of log types.

## Misc
This houses mostly random utility classes and generic math-heavy calculations.

* `Utils.java` has all of the utility methods used by multiple classes. Home to generic math and algorithms.

## MotionControllers
Holds all of the per-configured Motion-controllers. Mix of open and closed-loop controllers. Bang-band, PID, and I/O maps.

* `BasePID.java` highly configurable PID controller for general purpose use. Most other PID controllers will extend this.
* `DriveDistancePID.java` this is a position PID controller for the encoders on the drive train. Uses gyro for maintaining heading.
* `HeadingPID.java` this class is a position PID controller that controls the heading (in degrees) of the robot. Controls left and right sides if the drive train to spin the robot.

## Motors
These are all of the models for [common DC motors](http://motors.vex.com/vexpro-motors/) in FRC. You can group them together.

* `DCMotor.java` this class outlines all the attributes that a DC motor has. Also wraps around Sparks and TalonSR motor controllers. 
* `MotorGroup.java` this class groups `DCMotor`s together. Calculates combine attributes of the motor group. Has the same interfaces as a normal `DCMotor` because it uses the `DCMotorSpecs.java` interface.
* `DCMotorSpecs.java` is an interface that unifies `DCMotor`s and `MotorGroup`s. It's a series of getter methods for DC motor attributes.
* `775Pro.java` model for the [775Pro](http://motors.vex.com/vexpro-motors/775pro) motor. 
* `BAG.java` model for the [BAG](http://motors.vex.com/vexpro-motors/bag-motor) motor.
* `CIM.java` model for the [CIM](http://motors.vex.com/vexpro-motors/cim-motor) motor.
* `MiniCIM.java` model for the [MiniCIM](http://motors.vex.com/vexpro-motors/mini-cim-motor) motor.

## Sensors
These are common wrappers for wpilibj sensors with some added interface or conversion features.

* `AdjustedPOT.java` this simple converts an `AnalogPotentiometer` from it's native units to degrees.

## Vision
This will have all of the vision utilities. Mostly centered around the PIXY. Will have interface from cameras to degree differentials. 

## XboxController
Our team uses Xbox controllers because it's what most students have muscle memory with it and their very robust compared to other controller styles.

* `ButtonCallback.java` is an interface for defining the callback methods used for binding controller buttons.
* `Controller.java` is a class for getting the controller button and joystick states. Its a nice wrapper over wpilibj's `Joystick` class.
* `ControllerBinder.java` is a class that handles binding buttons for method calls.