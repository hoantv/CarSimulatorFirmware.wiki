## Game-specific config for Dirt Rally 2.0

Dirt Rally 2.0 will not recognise the VNMSim game controller device (VNM Wheel Firmware) out of the box. Support needs to be added manually, as follows:

Go C:\Program Files (x86)\Steam\steamapps\common\DiRT Rally 2.0\Input\devices and edit the file: device_defines.xml.

Add the following line before the tag: </device_list>
wheelbase V1

`<device id="{60006699-0000-0000-0000-504944564944}" name="vnm_wheelbase" priority="100" type="wheel" official="false"/>`

Wheelbase V2

`<device id="{A3D60483-0000-0000-0000-504944564944}" name="vnm_wheelbase" priority="100" type="wheel" official="false"/>`

Save the file, start the game and configure your wheel.