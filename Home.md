Welcome to the klipper_config_tld3pro wiki!

# Firmware installation
```
Check the box for "Enable extra low-level configuration options.
Micro-controller Architecture (Atmega AVR)
Processor model (atmega2560)
Processor speed (16Mhz)
Communication interface (UART0)
(250000) Baud rate for serial port
GPIO pins to set at micro-controller startup (none)
```

# FIXED: Fix dual extruder pre-heating
_Solution: Added `M109 S{temperature}` to my tool change gcode, before purging._

I'm having trouble getting the 2nd exrtuder to pre-heat automatically...

```
20:32:51  File opened:Calibration_Target_PETG.gcode Size:386755
20:32:51  File selected
20:35:15  echo: Selecting tool T0
20:35:15  // Extruder extruder already active
20:35:15  echo: Lefttmost extruder X-direction movement range not yet set, setting it now
20:35:15  echo: Setting leftmost extruder x-axis origin
20:35:15  echo: Extruder1 temperature target: 0.0
20:35:15  echo: X origin for left head will be set to 0 mm from left end of bed
20:35:15  echo: Xoffset will be set to: 0
20:36:04  echo: Selecting tool T1
20:36:04  echo: Parking the leftmost extruder
20:36:05  // Activating extruder extruder1
20:36:05  // Extrude below minimum temp
// See the 'min_extrude_temp' config option for details
20:36:05  !! Extrude below minimum temp
```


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