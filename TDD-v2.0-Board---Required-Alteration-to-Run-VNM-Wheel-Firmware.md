To run the VNM Wheel Firmware on a TDD v2.0 board, you need to disconnect the DAC output from pin 25 of the DB25 connector and connect pin PA4 to pin 25 of the DB25 connector. To do this:
* Cut the trace between the 2 pads below the DAC label (see diagram below)
* Bridge (join with solder) the two pads below the PA4 pin so that it connects PA4 to pin 25

This bypasses the built-in DAC chip on the TDD v2.0 Board and passes the torque command directly to pin 25 for processing by the software DAC that is built into the VNM Wheel Firmware.
