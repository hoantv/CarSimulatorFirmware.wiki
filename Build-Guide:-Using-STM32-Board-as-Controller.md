The best guide to wiring up an STM32 board is available on this thread: https://www.xsimulator.net/community/threads/450-mige-direct-drive-wheel-using-mmos-and-aasd.14657/

Please note that the guide DOES NOT describe any EMI management. This is essential to include as part of your build. See the section below on EMI management.

Wiring diagram (as shown on the thread):

![Wiring diagram](https://www.xsimulator.net/community/attachments/1-jpg.72525/)

Variations to the above are the following:
* The VNM Wheel Firmware does not implement Logitech G25 pedal wiring or shifter wiring. Therefore these connections should be excluded.
* The torque command output pin is PA4 (once passed through the software DAC built into the firmware). Therefore, pin PA4 needs to be wired to pin 25 on the DB25 connector.
