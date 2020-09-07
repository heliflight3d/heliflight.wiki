# RPM-Filter

The RPM-filter is a feature in the gyro filtering framework that uses the motor RPM information to identify and filter out vibrations that are coming from the rotating parts in a helicopter, i.e. motor, main rotor, tail rotor. Notch filters are automatically configured for each estimated vibration frequency and the it's harmonics. This allows less overall low-pass filtering on the gyro signal, as the notch filters are surgically removing the peaks only on the actual vibration frequencies.

The HF3D RPM-filter is based on the BetaFlight RPM-filter, but is more versatile and configurable.

The RPM-filter requires motor speed information to be available in the flight controller. There are two ways for obtaining it. 
These must be first configured for each motor.
* Frequency sensor
* Dshot bidirectional RPM telemetry

## Configuration

The RPM-filter can be turned ON with the feature flag: `feature RPM_FILTER`

There are 16 notch filter banks, each of which can be separately configured to filter out one frequency peak.
Each filter bank has it's own
* RPM source (motor index)
* Gear / frequency ratio
* Q-value
* Min frequency
* Max frequency

The CLI settings are the following. Each settings contains 16 values, one for each filter bank, respectively.

    set gyro_rpm_filter_bank_motor_index = 1,1,...
    set gyro_rpm_filter_bank_gear_ratio = 1000,500,...
    set gyro_rpm_filter_bank_filter_q = 250,250,...
    set gyro_rpm_filter_bank_min_hz = 20,20,...
    set gyro_rpm_filter_bank_max_hz = 1000,1000,...

_motor_index_ selects which motor the RPM information is obtained from. Value 0 disables the bank.

_gear_ratio_ defines the speed/frequency ratio between the RPM source and the peak frequency (x1000). For example, Trex-450 with 14T pinion and 150T main gear would be `150/14*1000 = 10714`. Likewise, the main rotor second harmonic would be `150/14*1000/2 = 5357`, etc. This allows arbitrary combinations of harmonics or sub-harmonics.

_filter_q_ selects the Q-value for the notch filter (x100). Typically 150..300.

_min_hz_ sets the minimum allowed frequency for the bank.

_max_hz_ sets the maximum allowed frequency for the bank.


## Filter Configurator Spreadsheet

There is a [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1tSVfp_U6Igt0mhnrdcc2M9zSLgSljWKkE8zxpF7NSio/edit?usp=sharing) for auto-generating the filter configuration.





