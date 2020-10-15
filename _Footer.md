1) Automatic Fan
The fan is temperature sensitive. It will have three different settings: low, mid, and high speed. The speed is controlled by the heat sensor and processor. The heat sensor will detect changes in the temperature and relay this data to the processor. The processor will use this data to change the speed of the fan. The different speed levels will be identified by different colored LEDs.

Sensor : Heat sensor to detect temperature.
Controller : ATMega328 will read the data from the heat sensor and set the fan speed.
Actuator : Turn on the fan for the predetermine setting (an variable actuator will adjust the fan switch, also the LEDs can be considered this as well right?)
2) Keypad Door Lock
The keypad door lock; will take an series of code on the keypad to lock or unlock the door

Sensor : Push buttons to enter sequence of numbers.
Controller : ATMega328 will read the numbers entered and determine if it is correct or not.
Actuator : Lock that locks/unlocks based on the processor.
3) Automatic Birdfeeder
The birdfeeder will work by detecting changes in light. When a bird approaches the feeder, the sensor will detect the motion. The processor will read the data from the light sensor. After a significant change, the processor will enable the motor to turn on. The motor will open some sort of door to dispense food for the bird.

Sensor: Light sensor to detect motion.
Controller: ATMega328 will read the changes in light to enable the motor.
Actuator: Motor which will open a door to dispense food.