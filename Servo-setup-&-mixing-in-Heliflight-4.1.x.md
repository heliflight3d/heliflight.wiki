# Servo setup & Servo mixing

***
**This page applies to HeliFlight3D version 4.1.x _only_**
***

### NOTES:

* It is important that you setup the initial servo min/max/center parameters before connecting your servos to Heliflight and powering them on, as improper output commands for an extended period of time could cause some servos to be damaged.
* Rebooting the flight controller via USB can lead to some pins being left with unknown output states.  If the servos are powered up while rebooting the flight controller via USB, sometimes this can result in the servos being driven to their maximum or minimum positions and binding there.  If you know why this happens and have an idea to fix it, then please submit a Pull Request with the fix!  Try to avoid this if possible by removing power from the servo bus while rebooting the flight controller via USB.  In general it is also a bad idea to have the ESC powered up while in the Command Line Interface, as certain CLI commands can send PWM outputs to the ESC as well.  At least disconnect two motor wires or remove the blades if you must change or test something in the CLI with the ESC powered up.

### Background

The first thing to know about servos in Heliflight is that they are a throwback all the way to Baseflight/Cleanflight.  The servo and motor control code implemented in Baseflight and Cleanflight was intended to be used for all sorts of flying contraptions, including multicopters, helicopters, and airplanes with a variety of different configurations.  This means that there is quite a lot of flexibility in the servo and motor mixing, but it also means that it the setup is not really intuitive or optimized for ease of use with single-rotor helicopters.

The code that drives the servos occurs in two parts.  The first part is the servo outputs.  Servo outputs are the PWM outputs (driven by timers) that are assigned to a pin on the STM32 microcontroller.  Servo outputs are numbered starting with 1.  The second part of the servo code is the servo mixer (smix).  The servo mixer assigns input channels to the various servos with different weighting factors.  The servo mixer then takes the final servo position calculation and sends that to a servo output.  It is important to note that the servo numbers used in the "smix" command do not usually correspond to the servo numbers in the servo outputs.  They do however follow the same order.  

This seemingly bizarre misalignment between the servo output number and the servo mixer output number exists because the servo mixer has many different servo output assignments that are possible, such as elevator, aileron, flapperon, rudder, tricopter tail, etc.  So each servo mixer outputs to a particular servo mixer output number, and then the servo mixer internal settings shifts the servo mixer outputs that it uses down to the actual servo output numbers (starting with 1).  For helicopters, the servo mixer outputs typically start with "2" and go up to "5".  The actual servo outputs start at "1" and go up to "4".  Each maintains the same order (elevator, left aileron, right aileron, tail).

### Servo outputs

The servo outputs for Heliflight are defined using the `resource SERVO <servo #> <pin>` command.  This tells Heliflight what servos are assigned to which pins on the STM32 microcontroller.  Each servo output pin must have a timer channel associated with it.  Please see the Wiki section on Resource Assignments for more guidance on Timer assignment.

Servo output resources are assigned using numbers starting with 1.  This means that "SERVO 1" is the first servo, "SERVO 2" is the second servo, and so on.  For a 3-servo swashplate, the "SERVO 1" output pin should be connected to the Elevator servo.  The "SERVO 2" output should be connected to the Aileron servo on the Left side, and the "SERVO 3" output should be connected to the Aileron servo on the Right side of the helicopter (looking at the helicopter from behind).  

The "SERVO 4" output pin should be connected to the tail servo for helicopters with a variable pitch tail.  Helicopters with fixed-pitch direct motor-driven tails will not use Servo 4.  Set the servo 4 resource to "none" with:  `resource SERVO 4 none`

### Servo update frequency

Servo update frequency is set with the `servo_pwm_rate` command.  At this time all servos share the same update frequency, so most likely you will need to set the servo update frequency to the upper limit of your cyclic servos.  Typically this is in the 200-333Hz range for modern digital cyclic servos.

`set servo_pwm_rate = 333`

NOTE:  The command `set servo_center_pulse` still exists in the settings file, but is not actually used by the code at this time.  Do not be alarmed by whatever it is set to.

### Servo output limits

Servo output min/max limits and center position are set with the "servo" CLI command.  This "servo" command uses the same servo output numbering used by the "smix" command, which is to say that it starts with "2" instead of "1" like the servo resource assignments do.  You will typically be changing the servo positions for servos 2 through 5.  You must however have "fake" servo settings for servos 0 and 1, otherwise the rules for servos 2-5 will not be evaluated by the mixer and the result will be no servo outputs.

The syntax of the servo command is:  `servo <smix servo #> <min us> <max us> <center us> <rate> <forward channel>`

Rate is always set to 100 and the last parameter (forwarding channel) is always -1.

Example servo settings for 1520us center cyclic servos and 760us center tail servo:
* `# servo`
* `servo 0 1000 2000 1500 100 -1`
* `servo 1 1000 2000 1500 100 -1`
* `servo 2 1020 2020 1520 100 -1`
* `servo 3 1020 2020 1520 100 -1`
* `servo 4 1020 2020 1520 100 -1`
* `servo 5 560 960 760 100 -1`
* `servo 6 1000 2000 1500 100 -1`
* `servo 7 1000 2000 1500 100 -1`

Initially you should set the servo outputs limits to the maximum range of your servos similar to how they are set above.  Now we can adjust the servo output limits to prevent binding.  To do this we will use the "servo_input_override" and "servo_position" CLI commands to find the maximum limits before binding occurs.

In order to set the servo limits you will need to override the servo mixer inputs that are driven by the outputs from the PID controller and Collective RC command.  Heliflight has a CLI command to facilitate this process.  Simply type into the CLI:  `servo_input_override ON`.  This will override all of the inputs to the servo mixer to "0".

Now you can adjust the position of each servo using the "servo_position" CLI command.  Type `servo_position` by itself to see the position of each servo.  Then type `servo_position <servo #> <offset>` to move the servo to a new position.  The offset value is a positive or negative number that will be added to the center position of the servo.  Adjust this value until the servo just begins to bind, and then back it off just a bit.  You can rapidly change this value by first setting it in the CLI and then using the up-arrow key on your keyboard to bring the previous command back up.  Simply backspace 2-3 times and then type in the new setting you want until you find the proper setting.  Note that the `servo_position` command will not drive a servo past the output limit configured with the `servo` command discussed above.  That is why you need to be sure that the output limits are initially set to the manufacturer's specified limits for your servos before you begin finding the min/max values appropriate for your particular helicopter.

After you have found a minimum or maximum offset value for a servo, type `servo_position` and note that raw output value for that servo.  Do this to find the min and max limits for each servo, and then go back and use the `servo` command discussed earlier to permanently set the min and max values for each servo output.

This is also a good time to find the center position of the tail servo.  Zero pitch is a fine setting for the tail servo center position.  It is also okay to have a little bit of pitch so long as it is in the direction that offsets the torque of the main motor.  Otherwise the tail may hunt a bit during spool-up until the integral term can find the right amount of offset.

As an example, after finding the minimum and maximum servo limits your new servo settings might be:
* `servo 2 1020 2020 1520 100 -1`
* `servo 3 1070 1870 1520 100 -1`
* `servo 4 1170 1970 1520 100 -1`
* `servo 5 610 855 732 100 -1`

Save your work in the CLI using the "save" command.

### CCPM mixing (servo mixing)

The main process flow for Heliflight is actually pretty simple.  The "rc" or "radio control" tasks take the roll, pitch, yaw, and collective commands from the receiver and then pass them on to the PID controller task.  The PID controller task then compares these RC commands (called the setpoint rate) to the movement sensed by the gyro (called the gyro rate) on the roll, pitch, and yaw axis.  The difference between the setpoint rate and the gyro rate becomes the "error rate" that the PID controller uses to calculate the amount of correction needed on the roll, pitch, and yaw axis.  The calculated correction is then assigned as the "input" to the servo mixer for the roll, pitch, and yaw channels.  The Collective input to the servo mixer comes directly from the RC (radio control) code.

The task of the servo mixer (smix) is then to take these inputs from the PID controller and convert them into the actual servo outputs.  This process is called Cyclic-Collective Pitch Mixing (CCPM).  The servo layout / servo arrangement around the swashplate results in a geometry that corresponds to different percentage of input that needs to be assigned to each servo from each input channel.  In Heliflight these mixing ratios are called "rates".  Each servo mixer (smix) command takes the input from a single input channel and assigns a percentage of that input to a single servo based on the "rate" assigned in that command.  The "rate" can be a positive or negative number that varies from 1 to 100.  The rate value is a percentage of the input that gets mixed into the output servo.

During each internal loop of the flight controller the servo mixer evaluates each of the smix commands in series, calculates the servo outputs for each command, and then sums up the outputs for each servo at the end.  This summed output value for each servo is then added (or subtracted if negative) to the center position of that servo output and sent to the servo output.

As an example of smix settings, for a 120-degree servo arrangement you will have 100% of the pitch (elevator) channel  input assigned to the elevator servo and 50% of the pitch channel input assigned to each of the aileron servos.  The Roll channel will be assigned with a "rate" of 87% to each of the aileron servos, and no assignment to the elevator servo.  The Collective input channel will be assigned 100% to the elevator servo and 50% to each of the aileron servos.  

The smix rule parameters for Heliflight are:  `smix <rule #> <servo #> <input #> <rate> 0 0 100 0`

Typical smix settings for 120-degree CCPM and a servo-controlled variable pitch tail look like this:
* `# servo mixer`
* `smix reset`
* `smix 0 2 8 100 0 0 100 0`
* `smix 1 2 1 100 0 0 100 0`
* `smix 2 3 8 -100 0 0 100 0`
* `smix 3 3 0 -87 0 0 100 0`
* `smix 4 3 1 50 0 0 100 0`
* `smix 5 4 8 100 0 0 100 0`
* `smix 6 4 0 -87 0 0 100 0`
* `smix 7 4 1 -50 0 0 100 0`
* `smix 8 5 2 100 0 0 100 0`

 You will need to "`save`" any changed smix settings in the CLI before they are used by Heliflight.  Do this before continuing setup any further!

NOTES:
* The input to the servo mixer is assumed to be on a "microsecond" of PWM output basis from the PID controller.  The scaling and calculations performed in the PID controller are limited to an output of +/- 500us with the pidsum_limit = 500 setting.  The value output from the PID controller then gets mulitplied by 0.7 before being passed to the servo mixer, which means the actual limit is +/- 350us.  The 0.7 scaling factor is a legacy of Baseflight/Cleanflight/Betaflight.  This value doesn't matter much so long as the maximum value output to the servos of 350us is enough to drive the servos to the cyclic limits that we define later on.  If you are having problems reaching your maximum desired cyclic limits then you can increase the "pidsum_limit" setting and increase the gains of the PID controller so that it creates larger output signals.  If you have to do this on your setup, please let us know so we can consider whether we should change this 0.7 multiplier.
* Heliflight currently includes a "swash ring" calculation by default.  This calculation limits the maximum combined deflection for the roll and pitch axes to the total pidsum_limit.  It does this by scaling down the inputs from the PID controller on each axis until the sum of their squares equals the pidsum_limit.  There is no swash ring applied to the input RC commands.
* More info on servo mixing can be found here:  https://github.com/James-T1/heliflight-3d/blob/master/docs/Mixer.md#custom-servo-mixing

### Setting correct servo directions

NOTE:
* Before attempting to go any further with the servo setup you will need to ensure that your receiver is setup correctly.  Please search and follow tutorials on how to properly setup your receiver in Betaflight.  You must ensure that the limits (1000-2000) are setup correctly and that stick movements on the transmitter reflect properly on the 3D model displayed on the Receiver tab of Configurator.  If your stick movements do not rotate the craft correctly, then do not proceed until you have fixed this!  Finally, you must ensure that moving the collective stick up INCREASES the RC command value shown on the screen for channel AUX1.  Reverse the collective channel on your transmitter if necessary to ensure that the AUX1/Collective channel operates properly.  If your transmitter’s collective stick controls AUX2 instead of AUX1, then the channel mapping in Heliflight can be changed in the Receiver tab of Configurator for JR/Spektrum/etc. 
* It is also imperative that you have verified the gyro orientation/rotation settings are correct by observing the model in the main Configurator screen as you rotate the flight controller board (or helicopter if the flight controller is already mounted).  The 3D model on the screen MUST rotate exactly as the board is rotating in real life, otherwise the stabilization and rescue functionality will crash the helicopter instead of keeping it stabilized.  If you have not yet mounted the FC board in the helicopter, make sure you test this in the same orientation that you intend to mount it in!

In order to get the swashplate responding correctly to stick movements it may be necessary to reverse the direction of some of the servo mixing rules for a given input channel and output servo combination.  This can be done by using a negative rate instead of a positive rate.  The best way to figure this out is to setup your smix rules with a default mixing for your servo geometry (e.g. 120-degree) and then power up the servos.  

First move the collective channel up and down and see which way the servos are moving.  If they are not moving the swashplate up and down correctly then you will have to observe and see which servo(s) need to be reversed.  You should then change the smix rule for the collective input going to each servo that is not moving correctly so that it has the same rate, but with a minus sign (-100 instead of 100).  Once you have fixed the collective smix rules you should ensure that the swashplate now responds properly to collective stick inputs.  On most helicopters the swashplate should move up when the collective stick moves up (with some notable exceptions like the Raptor E700).  

NOTE:
* You only need to change the smix rules that are incorrect.  You don't need to type every smix rule in each time.  Just type "smix" and then copy the rule that needs to be changed, paste it back into the CLI, and then add or remove the minus sign on the "rate".  
* Note that you will not see any servo mixer (smix) changes until you "save" in the CLI.  During the first few times of doing a setup in Heliflight it is probably a good idea to save after you change each smix rule so that you can immediately see the effects of the change you have made and confirm that it worked as you expected.  After going through this with a couple of helicopters you will probably be able to immediately see what needs to be changed on each axis and do all of the smix changes at once and then do a single "save" at the end.

Once the collective smix rules have the correct sign you can evaluate the servo movement on the roll and pitch axes.  Move the roll axis stick on the transmitter left and right.  If you observe a servo that needs to move the opposite direction in order to get the correct swashplate movement, then just change the sign of the rate for the appropriate smix rule so that the servo moves in the correct direction.  Do this again for the pitch axis.

For the yaw axis, you will need to rotate the main shaft in the correct rotation direction for the main blades and observe the direction of rotation of the tail blade grips.  You are looking to find the side of the tail blade grips that will be the leading edge.  Then, when you give a yaw command the tail servo will turn the tail blade grips to create pitch in the tail blades.  Observe the movement of the leading edge of the the tail blade grips.  The leading edge will effectively be "pulling" the tail in that direction.  If you give right yaw on the stick you should observe the leading edge of the tail blade grip rotating such that the tail will be pulled left and the helicopter will rotate clockwise.  If the blade grips rotate in the opposite direction, just change the rate of the Yaw input smix rule so that it is the opposite of what it was (-100 becomes 100, etc.).  It is also worth noting here that Heliflight currently only supports helicopters with clockwise main blade rotation.  This should be easily fixable in the source code, but no configuration parameter has been made yet.  The main problem is that all of the Yaw feedforward compensations will be in the wrong direction for helicopters with counter-clockwise main blade rotation.

At this point you should have all of your servo directions set correctly.  Please do not deviate from the proper setup described above.  Your helicopter will either crash instantly, or will crash instantly when the Rescue feature is used.  Either one will be bad.

### Setting up the center positions

In order to set the center position on your servos so that the swashplate is level at zero collective pitch, you will need to override the servo mixer output driven by the inputs from the PID controller.  As mentioned previously, Heliflight has a command to facilitiate this process.  Simply type into the CLI:  "servo_input_override ON"

The servo_input_override command will override the inputs from the PID controller and receiver and set them to zero for the Roll, Pitch, Yaw, and Collective inputs.  If you have set your servo center positions properly per the manufacturer's specifications using the "servo" command, this state will be the "center" position of your servos, and ideally the servo horn alignment and linkages on the helicopter will be setup so that this corresponds to zero collective pitch at the blade grips and a level swashplate.  If you have a setup tool like the Soko Helical, now is the time to mount it in the blade grips and get to work on it's setup process.  If you do not have a pitch tool, then the swashplate can easily be leveled by putting a zip tie around the main shaft and cutting it off just above the swashplate balls.

From here the setup is similar to any other flybarless controller.  The first step is to set the servo horn positions so that the linkage arms make a 90-degree angle to the servo arm.  Once this is set, evaluate your swashplate for level and check for zero collective pitch.  Rotate the servo horns and/or adjust the linkages so that the swashplate is level and you achieve zero collective pitch.  Once you cannot adjust the helicopter mechanically any further, use the "servo_position <servo> <offset>" command with small positive or negative offsets to move each servo until the swashplate is level.  Now type "servo_position" and note the raw position of each servo.  Take that raw position for each servo and update the center value of the servo output settings using the "servo" command.

As an example, after finding the minimum and maximum servo limits your new servo settings might be:
* `servo 2 1020 2020 1532 100 -1`
* `servo 3 1070 1870 1496 100 -1`
* `servo 4 1170 1970 1515 100 -1`
* `servo 5 610 855 732 100 -1`

Save your work in the CLI using the "save" command.  Now your flight controller should reboot with the swashplate level and at zero pitch when the sticks are centered.

### Setting min/max collective

In order to set the minimum and maximum collective we will use the `servo_input_override` command to adjust the collective channel input value.  First turn on the input override by typing `servo_input_override ON`.  Next, adjust the collective channel up and down using `servo_input_override 0 <offset>`.  Find the setting (between 0 and 500) that provides the desired amount of collective pitch.  You can test both positive and negative offsets, but they should give similar values if you properly zero'd the collective pitch in the previous step and the helicopter geometry is good.  Note the collective channel value that provides your desired pitch.

NOTE:
* You can see the override value for each input channel by typing `servo_input_override` without any additional parameters.

Now we will use the value you noted to scale our smix rules for the collective input channel.  Divide the value you noted by 500.  This fraction will then be mulitplied by the "rate" of each collective channel smix rule so that our collective channel will be scaled appropriately up to the maximum collective you chose in the previous step.  

For example, if the smix rule for the collective input (input 8) on the elevator servo (servo 2) was "-100" and your collective input override value was 200, then we would multiply -100 x 200/500 = -40 and put that value back into the smix rule.  Do this for both of the other collective input smix rules for the other two servos as well.  Now "save" your changes to the smix rules.

The smix rules for a collective input override requirement of 200 might look like this (depending on your servo directions):
* `smix 0 2 8 -40 0 0 100 0`
* `smix 2 3 8 -40 0 0 100 0`
* `smix 5 4 8 40 0 0 100 0`

After the FC reboots the servo_input_override will be automatically turned off.  Move the collective stick and at maximum and minimum throws you should get the maximum and minimum collective values that you desired.

### Setting the min/max cyclic

The process of setting the min and max cyclic values is similar to setting the min and max collective, however the cyclic values will need to be checked for both the roll and the pitch axis.  Each axis can have separate scaling factors applied to the smix rates.

First turn on the input override by typing `servo_input_override ON`.  Next, adjust the roll channel up and down using `servo_input_override 2 <offset>`.  Find the setting that provides the desired amount of cyclic pitch on the roll axis.  You can test both positive and negative offsets, but they should be similar if the swashplate level was set correctly and the helicopter geometry is good.  

Re-zero the input override for the roll channel (2) and then perform the same process for the pitch channel (3).  Note the values for the pitch axis when you reach your desired cyclic pitch.

Now we will use the values you noted to scale our smix rules for the roll and pitch smix rules.  Divide the value you noted for each axis by 500.  This fraction will then be mulitplied by the "rate" of each roll or pitch channel smix rule so that our input channels will be scaled appropriately to the maximum cyclic you chose in the previous step.  

For example, if the smix rule for the roll input on the elevator servo was "-87" and your cyclic input value was 450, then we would multiply -87 x 450/500 = -78 and put that value back into the smix rule.  Do this for all of the roll and pitch input smix rules for each servo.  Now "save" your changes to the smix rules.

The smix rules for a cyclic input override of 450 on the roll and pitch channels might look like this (depending on your servo directions):
* `smix 3 3 0 -78 0 0 100 0`
* `smix 6 4 0 -78 0 0 100 0`
* `smix 1 2 1 -90 0 0 100 0`
* `smix 4 3 1 45 0 0 100 0`
* `smix 7 4 1 -45 0 0 100 0`

After the FC reboots the servo_input_override will be automatically turned off.  Move the roll and pitch sticks and ensure that the swashplate still moves in the correct directions.  You may not achieve the full desired cyclic pitch from the stick movements depending on your PID gains and other settings.  This is okay so long as a servo_input_override of 500 for the roll and pitch channels gives the desired cyclic pitch.  It is worth re-checking this in the CLI to ensure you have set the smix rates up properly.

### Tail servo smix scaling

Scaling the tail servo is not really necessary, however if you want to use similar Yaw axis gains between helicopters then you can scale the yaw axis smix rate on each helicopter to the same maximum output range.  I have been scaling my helicopters to "740" maximum servo range.  For example, on my helicopter with a 760us tail servo with min/max range of 610-855us (855-610=245us total range) I scaled it to 740 by calculating 245/740=0.33.  I then changed the "rate" on my Yaw channel smix rule to -33 instead of -100, which allows me to use similar gains on that 760us tail servo (overall range of 245us) as I do on my Gaui X3 with a 1520us center tail servo (overall range of 740us).  The alternative would have been to instead reduce my tail gains on the helicopter with the 760us servo down to 33% of the gains on the Gaui X3.

The smix rule for a 0.33 multiplier on the Yaw axis might look like this:
* `smix 8 5 2 -33 0 0 100 0`

### End Result

At this point you should now have all of your servo outputs configured correctly and ready to support stable flight.  They will also be scaled in such a way that you can use the full range of your transmitter's stick throws and your PID controller gains should be similar across helicopters of the same size.  Nice!

The final set of smix rules for the examples above ended up being:
* `# servo mixer`
* `smix reset`
* `smix 0 2 8 -40 0 0 100 0`
* `smix 1 2 1 -90 0 0 100 0`
* `smix 2 3 8 -40 0 0 100 0`
* `smix 3 3 0 -78 0 0 100 0`
* `smix 4 3 1 45 0 0 100 0`
* `smix 5 4 8 40 0 0 100 0`
* `smix 6 4 0 -78 0 0 100 0`
* `smix 7 4 1 -45 0 0 100 0`
* `smix 8 5 2 -33 0 0 100 0`

### Congratulations, you are now done with the servo setup!