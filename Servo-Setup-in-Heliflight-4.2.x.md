# WIP WARNING - WORK IN PROGRESS - DON'T READ THIS

***
**This page applies to HeliFlight3D version 4.2.x _only_**
***

### NOTES:

* It is important that you setup the initial servo min/max/center parameters before connecting your servos to Heliflight and powering them on, as improper output commands for an extended period of time could cause some servos to be damaged.
* Rebooting the flight controller via USB can lead to some pins being left with unknown output states.  If the servos are powered up while rebooting the flight controller via USB, sometimes this can result in the servos being driven to their maximum or minimum positions and binding there. If you know why this happens and have an idea to fix it, then please submit a Pull Request with the fix!  Try to avoid this if possible by removing power from the servo bus while rebooting the flight controller via USB.  In general it is also a bad idea to have the ESC powered up while in the Command Line Interface, as certain CLI commands can send PWM outputs to the ESC as well.  At least disconnect two motor wires or remove the blades if you must change or test something in the CLI with the ESC powered up.

### Background

The servo setup code was restructured for HeliFlight3D 4.2. All the old Betaflight code was removed, and replaced with a generic servo setup.  Any instructions or advice how to setup servos for earlier HF3D versions DO NOT APPLY any more.

### Servo outputs

The servo outputs for Heliflight are defined using the `resource SERVO <servo #> <pin>` command.  This tells Heliflight what servos are assigned to which pins on the STM32 microcontroller.  Each servo output pin must have a timer channel associated with it.  Please see the Wiki section on Resource Assignments for more guidance on Timer assignment.

Servo output resources are assigned using numbers starting with 1.  This means that "SERVO 1" is the first servo, "SERVO 2" is the second servo, and so on.  For a 3-servo swashplate, the "SERVO 1" output pin should be connected to the Elevator servo.  The "SERVO 2" output should be connected to the Aileron servo on the Left side, and the "SERVO 3" output should be connected to the Aileron servo on the Right side of the helicopter (looking at the helicopter from behind). 

The "SERVO 4" output pin should be connected to the tail servo for helicopters with a variable pitch tail.  Helicopters with fixed-pitch direct motor-driven tails will not use Servo 4.  Set the servo 4 resource to "none" with:  `resource SERVO 4 none`

While this is the most common setup, it is possible to use arbitrary servo numbering, if the mixer rules are updated accordingly.


### Servo update frequency

Servo update frequency is set with the `servo_pwm_rate` command.  At this time all servos share the same update frequency, so most likely you will need to set the servo update frequency to the upper limit of your cyclic servos.  Typically this is in the 200-333Hz range for modern digital cyclic servos.

    set servo_pwm_rate = 333

### Servo output limits

Servo output min/max limits, center position, and trim are set with the "servo" CLI command.  This "servo" command uses the same servo output numbering used by the "mixer" command. You will typically be changing the servo positions for servos 1 through 4.  
The syntax of the servo command is:

    servo <servo#> <min us> <max us> <center us> <rate> <freq> <trim>

Example servo settings for 1520us center cyclic servos and 760us center tail servo:

    # servo
    servo 1 1100 1900 1520 -1000 0 0
    servo 2 1100 1900 1520 -1000 0 0
    servo 3 1100 1900 1520 1000 0 0
    servo 4 550 925 760 -1000 0 0

Initially you should set the servo center and outputs limits to the nominal values for your servos 1000/2000/1520.  Then you can fine tune them using the "servo override" CLI commands. With this command you can set the servo to an arbitrary position, and this way find the exact center position and limits of the free moment.

It is usually easier to find the center position for each servo before installing them into the frame. Once you have the servos connected and powered up, you can type `servo override <servo#> <position>` to move the servo to a new position. Then adjust the position until the servo arm is fully centered, i.e. perpendicular. Mark down this value for each servo.

This is also a good time to find the center position of the tail servo.  Zero pitch is a fine setting for the tail servo center position.  It is also okay to have a little bit of pitch so long as it is in the direction that offsets the torque of the main motor.  Otherwise the tail may hunt a bit during spool-up until the yaw gyro can find the right amount of offset.

Type `servo override` to see the current override status. To turn off servo override for all servos, simply type `servo override off`.

Later, you need to adjust the min and max movement limit for each servo. Using the same `servo override` command, adjust the position value until the servo just begins to bind, and then back off just a bit. Write down these values for each servo.

Finally, you will need to use the `servo` command again to enter the center, and min/max values permanently.

