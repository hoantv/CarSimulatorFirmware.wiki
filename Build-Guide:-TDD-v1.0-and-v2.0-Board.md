Building the setup with a TDD Board is greatly simplified versus an STM32 board build.

The relevant [EMI management](https://github.com/hoantv/CarSimulatorFirmware/wiki/Managing-EMI-(Interference)) steps have been incorporated in the instructions below, however, refer to that page for additional information on how to manage interference.

Follow these steps:

1. Wire up an EMI filter into the AC input cable that runs from your wall plug to the AASD servo drive.
2. Connect the AC input cable to the AASD servo drive as per the following image. Remember to connect the Earth wire too.

![Servo Drive Power Wiring](https://www.xsimulator.net/community/attachments/screenshot_20200506-120511_gallery-jpg.72535/)

3. Replace the motor power cable (running from the AASD servo drive to the motor) with the shielded cable. Be sure to properly “earth” the shield otherwise the shield won’t be as effective.
4. Install the ferrite bead around the U, V and W cables (not the Earth cable) close to the servo drive connections.
5. Connect the motor power cable U, V, W and Earth wires to the AASD servo drive as shown above.
6. Plug the Encoder cable into the motor and the servo drive.
7. Plug the DB25 cable into the servo drive and the TDD board.
8. Wire the Estop button into the TDD board using the NC (normally closed) terminal of the Estop switch. See [this page](https://github.com/hoantv/CarSimulatorFirmware/wiki/Important-Notes-for-Building-the-AASD-Wheelbase) for why this is important.