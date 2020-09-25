Heliflight's mixer combines various inputs to drive the motor(s) and servos on your helicopter.  It can be called by typing "mixer" in the Configurator's Command Line Interface (CLI).

Custom mixer rules allow us to drive our servos and motors from the various inputs using scaling factors we choose during setup.  The inputs to the mixer can be direct radio control (RC) commands, or stabilized inputs from our PID controller.  Those inputs will then be scaled and directed to various outputs like motors and servos.  We will discuss the mixer motor outputs first, and then the mixer servo outputs.

It is important to note that each mixer rule has a rule number associated with it, and that there are a maximum of 32 rules allowed.  The mixer rules are evaluated in numerical order, but since the basic mixer rules we use just add values together the order of the rules is not really important.  In this case, the rule number is just there so you can remove or overwrite an existing rule by referencing it with it's rule number.

### Motor output resources

The motor outputs for Heliflight are defined using the `resource MOTOR <motor #> <pin>` command.  This tells Heliflight which  motors are assigned to which pins on the STM32 microcontroller.  Each motor output pin must have a timer channel associated with it.  Please see the Wiki page on [**Resource Assignments**](https://github.com/Heliflight3D/HeliFlight/wiki/Resource-Assignment-for-Flight-Controller-Boards) for more guidance on assigning motor pins and timers.

Motor output resources are assigned using numbers starting with 1.  "MOTOR 1" should be setup as the main motor, and "MOTOR 2" setup as the tail motor (for motor-driven tail helicopters).  

### Motor mixing

As an example, the line below will mix the output of our main motor governor (G1) into the output resource assigned to Motor 1 (M1).
* `mixer rule 9 set  G1  M1  0  1000      0  1000`

This rule will tell Heliflight that we want to control the output to a single speed controller.  Heliflight will then use the main motor governor code to look at some other parameters and determine how to convert the Throttle RC command from the receiver into an output command to the Electronic Speed Control (ESC).

First, Heliflight's governor will check the `gov_max_headspeed` setting to see if it is non-zero.  If this setting is zero Heliflight will then pass-through the throttle signal to the ESC.

Second, Heliflight will check the `spoolup_time` setting to see if it needs to slowly ramp up the throttle until the main motor is at full speed.  If spoolup_time is zero, then the throttle signal will be directly passed through to the ESC without any change.  This can work well for ESCs with an internal governor mode that includes a soft spool-up.  If spoolup_time setting is greater than zero, the throttle signal will be slowly ramped up from zero to the Throttle RC command value over the course of spoolup_time seconds.  This works well for ESCs running in Airplane mode or Helicopter external governor mode.

The motor mixer will use other settings depending on the ESC protocol chosen by the user.  Standard PWM protocol uses `min_command` and `max_command` values to determine what the output PWM value will be.  The `min_throttle` command is not used for the main motor in Helflight for safety reasons.  The `min_command` value will always be the lowest output value for the main motor.  The DSHOT protocol uses the `dshot_idle_value` setting to set the minimum motor command while armed, but this is only applied to the tail motor so that it won't stop during flight.  Again, for safety reasons the main motor will always use the absolute minimum value which corresponds with fully off.

If you need to calibrate the throttle endpoints for your ESC that uses standard PWM control, you can connect to the flight controller via a USB cable and then enter the Motor tab in Configurator.  Enable the motor outputs with the switch and then set the motor 1 slider to whatever position is required by the ESC when it starts up.  Now apply battery power to the ESC (with the blades and/or motor wires disconnected!) and then use the motor 1 slider to change the throttle output to the ESC as required by the ESC manufacturer's process to calibrate the throttle endpoints.  You should only do this AFTER you have set the `min_command` and `max_command` values to your desired setting.

### Servo Mixing

To see detailed information on setting up the mixer rules for servos, please see the [**Servo Setup & Servo Mixing**](https://github.com/Heliflight3D/HeliFlight/wiki/Servo-setup-&-Servo-mixing) wiki page.

### More Info

While the mixing in Heliflight is based on Baseflight/Cleanflight, the mixer has been significantly reworked and simplified.  The confusing servo ordering and mixer profiles from Betaflight have been completely scrapped, and now only a single custom mixer is used for both servo and motor outputs.  The servo and motor control code implemented in Baseflight and Cleanflight was intended to be used for all sorts of flying contraptions, including multicopters, helicopters, and airplanes with a variety of different configurations.  While the simplification of this code in Heliflight 4.2 has made things more straightforward, there is still quite a lot of flexibility in the servo and motor mixing which means that the setup can still be confusing for new users until we have a simplified GUI front-end in place.  Referencing old Betaflight mmix/smix documentation and videos will add more confusion than it solves, so please do not bother.

