Welcome to the klipper_config_tld3pro wiki!

# TODO: Filament runout sensors
I need to figure out which pin to use

References:
* https://github.com/zellneralex/klipper_config/blob/master/runout.cfg
* https://www.klipper3d.org/Config_Reference.html#board_pins
* https://github.com/FracktalWorks/Julia-Advanced-Marlin-2/blob/9ef3a29feeb42fd3cbaeca36119c4e9a836d6622/Marlin-bugfix-2.0.x/Marlin/src/pins/ramps/pins_TENLOG_D3_HERO.h or https://github.com/knowonehome/Marlin-2.0.x-HEVO/blob/d97254377a805fd468dcba267a928427a180572d/Marlin/src/pins/ramps/pins_TENLOG_D3_HERO.h



```
[filament_switch_sensor RunoutSensor]
#I assume this is so we can use a custom macro instead.
pause_on_runout: False

#Maybe add letting just the extruders cool down, need the bed to stay hot!
runout_gcode: PAUSE

#Commenting out the RESUME gcode as I don't want the printer to start as soon as the sensor is triggered. Maybe bring the extruder back up to temp?
#insert_gcode: RESUME

#which pin??
switch_pin: !PC2
```

# TODO: Firmware retraction
Enables changing retraction settings mid-print!
https://www.youtube.com/watch?v=T4N59u4wm-Y