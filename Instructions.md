# Building the PCB
* Start with populating the SMD components
* Do the connectors last
* The schematic can be found [here in the repository](https://github.com/smyp/aggi/blob/master/afterglow_gi_nano/afterglow_gi_nano.pdf)
* A BOM listing all components can be found [here](https://github.com/smyp/aggi/blob/master/afterglow_gi_nano/afterglow_gi_nano_bom.ods)

![Populated v1.0 PCB](https://github.com/smyp/aggi/blob/master/doc/images/pcb_v10_populated.jpg)

Make sure to fix the broken connection from Q3 to Pin 3 on J120!

![v1.0 PCB Fix](https://github.com/smyp/aggi/blob/master/doc/images/pcb_v10_q3fix.jpg)

# Power Supply
The board needs to be supplied from an external power supply. Currently the firmware on the Arduino is hardcoded to operate with 12 volts. However, by design the board can operate from 8 to 14 volts.
Make sure the power supply is powerful enough to drive all your lamps. With full lines (90 lamps) this can easily sum up to 5-8A!

Here is an example of a 12V power supply mounted on the cabinet bottom:
![Mounted 12V power supply](https://github.com/smyp/aggi/blob/master/doc/images/power_supply_12V_mounted.jpg)

# Connectors

# Mounting