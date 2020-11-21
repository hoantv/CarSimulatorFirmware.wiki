To run the VNM Wheel Firmware on a TDD v2.0 board, you need to disconnect the DAC output from pin 25 of the DB25 connector and connect pin PA4 to pin 25 of the DB25 connector. To do this:
* Cut the trace between the 2 pads below the DAC label (see diagram below)
* Bridge (join with solder) the two pads below the PA4 label so that it connects PA4 to pin 25

This bypasses the built-in DAC chip on the TDD v2.0 Board and passes the torque command directly to pin 25 for processing by the software DAC that is built into the VNM Wheel Firmware.

![TDD v2.0 Close Up Circuit](https://media.discordapp.net/attachments/717602866549882880/772346454466887700/IMG_20200914_202836.jpg?width=736&height=705)

![TDD v2.0 Circuit](https://media.discordapp.net/attachments/717602866549882880/772346605679542282/IMG_20200914_202616.jpg?width=691&height=705)