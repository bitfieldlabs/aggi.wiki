# Building the PCB
* Start with populating the SMD components
* Do the connectors last
* The schematic can be found [here in the repository](https://github.com/smyp/aggi/blob/master/afterglow_gi_nano/afterglow_gi_nano.pdf)
* A BOM listing all components can be found [here](https://github.com/smyp/aggi/blob/master/afterglow_gi_nano/afterglow_gi_nano_bom.ods)

![Populated v1.0 PCB](https://github.com/smyp/aggi/blob/master/doc/images/pcb_v10_populated.jpg)

On PCB v1.0 make sure to fix the broken connection from Q3 to Pin 3 on J120!

![v1.0 PCB Fix](https://github.com/smyp/aggi/blob/master/doc/images/pcb_v10_q3fix.jpg)

# Power Supply
The board needs to be supplied from an external power supply. Currently the firmware on the Arduino is hardcoded to operate with 12 volts. However, by design the board can operate from 8 to 14 volts.
Make sure the power supply is powerful enough to drive all your lamps. With full lines (90 lamps) this can easily sum up to 5-8A!

Here is an example of a 12V power supply mounted on the cabinet bottom. The 220V connect to the switch box in the front of the cabinet (after the switch!). The 12V output is wired to the Afterglow GI board in the backbox.
![Mounted 12V power supply](https://github.com/smyp/aggi/blob/master/doc/images/power_supply_12V_mounted.jpg)

# Connectors
To connect the board to the CPU bus you need to create a 34pin ribbon cable with 3 connectors. Two connectors go the the existing connectors on the CPU and PPD board, the third one extends to the Afterglow GI board.

![Ribbon cable extension](https://github.com/smyp/aggi/blob/master/doc/images/pcb_v10_mounted_2.jpg)

Depending on the mounting point of the board in the backbox you will have to extend the GI lines. For this purpose you can create extension cables that will coneect to the existing J119, J120 and J121 connectors via a Z-connector.

![11pin extension cable with Z-connector](https://github.com/smyp/aggi/blob/master/doc/images/cable_extension_11pin_with_zconnector.jpg)

# Mounting
The board can be mounted on the left side of the backbox.

![Mounted board](https://github.com/smyp/aggi/blob/master/doc/images/pcb_v10_mounted_1.jpg)