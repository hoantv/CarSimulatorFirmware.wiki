The best guide to wiring up an STM32 board is available on this thread: https://www.xsimulator.net/community/threads/450-mige-direct-drive-wheel-using-mmos-and-aasd.14657/

Please note that the guide on XSimulator DOES NOT describe any EMI management. Peacemaker was able to run his rig for a while without any issues, but randomly started picking up EMI issues. It is therefore best to build in EMI management as part of your build from scratch. Refer to instructions for [EMI Management](https://github.com/hoantv/CarSimulatorFirmware/wiki/Managing-EMI-(Interference)).

Wiring diagram (as shown on the thread):

![Wiring diagram](https://www.xsimulator.net/community/attachments/1-jpg.72525/)

Variations to the above are the following:
* The VNM Wheel Firmware does not implement Logitech G25 pedal wiring or shifter wiring. Therefore these connections can be excluded.
* The torque command output pin is PA4 for the VNM Wheel Firmware. This is the torque output once passed through the software DAC built into the firmware. Therefore, pin PA4 needs to be wired to pin 25 on the DB25 connector (and not PE9 as shown in the instructions).
