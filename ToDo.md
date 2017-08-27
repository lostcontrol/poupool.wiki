# Installation

* [x] Connect poupool to home network
* [x] Test HW function (--test-mode)
* [x] Review default values in default_settings.py
* poupool.py
    * [ ] TankSensorDevice ADC min/max (should correspond to 0%/100%)
* tank.py
    * [ ] hysteresis
    * [ ] levels_too_low
    * [ ] levels_eco/levels_overflow
* filtration.py
    * [ ] backwash timing
* [x] Run default_settings.py
* [x] Setup poupool.service for automatic startup
* [x] Basic test via mosquitto_pub
* [x] Setup openHAB