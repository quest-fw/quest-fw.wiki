Options for spinning motors:

(1) In use now, but relies on hard-to-get hardware (any Atmel-based ESC with SimonK firmware, with I2C pads exposed):
https://hobbyking.com/en_us/afro-20a-multi-rotor-esc-simonk-firmware.html
https://hobbyking.com/en_us/afro-20a-race-spec-mini-esc-with-bec.html

Connect SCL and SDA with a Sparkfun / Adafruit bidirectional I2C level shifter to J10 I2C lines on the Snapdragon Flight Pro

Driven by this code module:
https://github.com/genemerewether/quest-fw/tree/quest-master/Gnc/Ctrl/ActuatorAdapter

I identify open-loop / feedforward mappings between I2C command and RPM for a given prop/motor combo, then apply proportional feedback control on any error after feedforward commands are sent and RPM feedback is received. In addition to that calibration, also requires thrust coefficient calibration for the chosen propeller.

Firmware for the ESC is here, including pre-compiled versions:
https://github.com/genemerewether/tgy/tree/old/twobyte_fb

There is open-source hardware that I've been trying to get reliable access to, but we have had trouble fabbing the units correctly:
https://github.com/bluerobotics/BlueESC/tree/BlueESC-Basic-w-FET-Drivers
Drivers for this alternate firmware are also in the flight stack (see the 3 different I2C modes in ActuatorAdapter).

(2) Hardware-agnostic, easy-to-wire, but makes research on thrust mixing and attitude rate control more difficult. Also, no RPM feedback.
https://github.com/genemerewether/quest-fw/tree/quest-master/Drv/Mavlink/ActuatorControls

Connect Snapdragon Flight Pro J10 TX to Pixhawk serial RX. The attitude rate loop is closed on the Pixhawk (Offboard mode, flags set to ignore the attitude component of the message, and track angular rates). Requires calibration for what the max thrust level of the Pixhawk (throttle set to 1) is in Newtons.

Just connect a Pixhawk running PX4 (Looks like Ardupilot doesn't support sending attitude rate + throttle commands) and wire up the UART
https://github.com/ArduPilot/ardupilot/blob/master/ArduCopter/GCS_Mavlink.cpp#L904