
## Getting started

Ok, so you have Peaqev installed or considering installing it, great! 
When using Peaqev it's important that you disable any smart-charging capabilities/schedules on your charger. If you do not do this, they will try and override Peaqev making the logic not working properly.

## Q/A

### When does the car start charging?
For the car to start charging the sensor `sensor.peaqev_charger_controller` has to show status Start
That status comes from a combination. First is the `sensor.peaqev_hour_controller` that has to state "Charging allowed", based on either your set non-hours or on Nordpool-pricing being low enough.
The secondary sensor telling that it's ok is `sensor.peaqev_threshold`. This sensor is the *magic* of peaqev and is a measurement on what percentage of your current peak you are predicted to end up at in the end of this hour. 
Perhaps over-explained, but there is also a start_threshold attribute on this sensor, and that number has to be higher than the state of the sensor for it to let the car start charging.

### Can peaqev break my peak energy?
Yes, it can. But in almost all cases of broken peaks peaqev has detected the issue before you and stopped the charger to minimize the damage.
But remember that there is no guarantee.

### If i raise my peak from the laundry machine or heat-pump, what happens to peaqev then?
If the peak is increased peaqev will know about this (given that Home Assistant is running) and the next time you charge it will adhere to the new peak instead. 
The reason for this is that if you already have a higher charged peak for the month/week or whatever your cycle is, there is no need to stop the charger and prolong the duration of charging. This gives you some more speedy charging than before the increase, since you now are already paying for it.

### The hours are not set according to el-price
 1. Did you check the "Price aware charging (requires Nordpool)" in setup?
 2. Do you have the correct Nordpool-integration installed? Peaqev only accepts [this one](https://github.com/custom-components/nordpool).
 3. Check the logs

### What does actually max and min-prices do?
_applies to those with smart-price active_
The prices are secondary thresholds for the charger to know when to always stop (> max-price) or always let you charge (< min-price).
The hours calculated for charging will always be done from Nordpool's fluctuations, hence not all hours below max-price are equal to charging-hours.

### What does the switch do?
- The `switch.peaqev_charger_enabled` is just a power-switch to tell Home Assistant wheter Peaqev is operational or not. There could be occasions where you do not want peaqev to start/stop your charger, for instance if you are not home. 
With the switch and other HA-logic you could easily set up automations to turn off peaqev when you are away to avoid others charging.
So, the switch does not turn charging on and off per se, but if you are charging and turn off peaqev, the charger will try and turn off

### My peak sensor is forgotten after each reboot
It is paramount that you do not exclude peaqev from your recorder in Home Assistant. Peaqev happens soley inside your instance (we currently don't collect or store any data elsewhere) and if you do not store this data peaqev cannot function as desired. "What is the recorder?" you may ask. Well, if you don't know this is probably not the issue for you. The recorder is the database where Home Assistant keeps histories and some users tweak it to speed up the system.