Welcome to the klipper_config_tld3pro wiki!

# TODO: Filament runout sensors
I need to figure out which pin to use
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

