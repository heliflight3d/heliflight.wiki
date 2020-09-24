# Mixers in Heliflight

***
**This page applies to HeliFlight3D version 4.1.x _only_**
***

There are two different Mixers in Heliflight, and one setting that drives changes in both of those mixers.  The two mixers used by Heliflight are the Motor mixer (mmix) and the Servo mixer (smix).

The top-level mixer setting is just called "mixer", and this setting sets up the motor and servo mixer assignments.  Currently Heliflight uses the "CUSTOMAIRPLANE" mixer setting that allows us to use custom motor and servo mixing rules.  To set this mixer type, use the command `mixer CUSTOMAIRPLANE` in the Configurator Command Line Interface (CLI).
* `mixer CUSTOMAIRPLANE`

### Motor Mixer (mmix)

The motor mixer, like the servo mixer, uses custom rules that we can set.  These rules tell the motor mixer how many motors (ESCs) we want to control.  For most helicopters with a variable pitch tail, this will be one motor (the main motor).  In this case we will have one motor mixer rule (rule 0):
* `mmix reset`
* `mmix 0  1.000  0.000  0.000  0.000`

This rule will tell Heliflight that we want to control the output to a single speed controller.  Heliflight will then look at some other parameters to determine how to convert the Throttle RC command from the receiver into an output command to the Electronic Speed Control (ESC).

First, Heliflight will check the `gov_max_headspeed` setting to see if it is non-zero.  If this setting is zero Heliflight will then pass-through the throttle signal to the ESC.

Second, Heliflight will check the `spoolup_time` setting to see if it needs to slowly ramp up the throttle until the main motor is at full speed.  If spoolup_time is zero, then the throttle signal will be directly passed through to the ESC without any change.  This can work well for ESCs with an internal governor mode that includes a soft spool-up.  If spoolup_time setting is greater than zero, the throttle signal will be slowly ramped up from zero to the Throttle RC command value over the course of spoolup_time seconds.  This works well for ESCs running in Airplane mode or Helicopter external governor mode.

The motor mixer will use other settings depending on the ESC protocol chosen by the user.  Standard PWM protocol uses `min_command` and `max_command` values to determine what the output PWM value will be.  The `min_throttle` command is not used for the main motor in Helflight for safety reasons.  The `min_command` value will always be the lowest output value for the main motor.  The DSHOT protocol uses the `dshot_idle_value` setting to set the minimum motor command while armed, but only for the tail motor.  Again, for safety reasons the main motor will always use the absolute minimum value which corresponds with fully off.

If you need to calibrate the throttle endpoints for your ESC that uses standard PWM control, you can connect to the flight controller via a USB cable and then enter the Motor tab in Configurator.  Enable the motor outputs with the switch and then set the motor 1 slider to whatever position is required by the ESC when it starts up.  Now apply battery power to the ESC (with the blades and/or motor wires disconnected!) and then use the motor 1 slider to change the throttle output to the ESC as required by the ESC manufacturer's process to calibrate the throttle endpoints.  You should only do this AFTER you have set the `min_command` and `max_command` values to your desired setting.

### Servo Mixer (smix)

To see detailed information on setting up the Servo mixer rules, please see the [**Servo Setup & Servo Mixing**](https://github.com/Heliflight3D/HeliFlight/wiki/Servo-setup-&-Servo-mixing) wiki page.

### More Info

More info on Mixers in Heliflight can be found here:
* https://github.com/Heliflight3D/HeliFlight/blob/master/docs/Mixer.md