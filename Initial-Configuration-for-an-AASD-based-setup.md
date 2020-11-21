### Before Continuing

Make sure your setup is in the following state before continuing:

1. AASD drive is switched on.
2. All parameters have been set to initial values as per instructions provided [here](https://github.com/hoantv/CarSimulatorFirmware/wiki/AASD-Servo-Driver-Parameters-and-Functions).
3. You have run the steps to configure the servo drive parameters and your Pn190 value ([here](https://github.com/hoantv/CarSimulatorFirmware/wiki/AASD-Servo-Drive-Parameter-Configuration-and-Calibration)).
4. You have flashed the firmware to your controller (like [this](https://github.com/hoantv/CarSimulatorFirmware/wiki/Flashing-the-Firmware)).
5. Your Controller board is plugged in.
6. The Configurator app is running and the state shows “Connected”.

### Initial Configuration

Follow these steps to configure your wheelbase with the Configurator app:

1. Go to _Setup_ > _Preferences_, and disable “Enable Encoder Position Correction”. Click OK.

![Disable Encoder Position Correction](https://i.ibb.co/x71dSFY/disable-encoder-position-correction.png)

2. Go to the _Hardware_ tab and select the following:<br>
     a. Mode: _PWM & Dir_<br>
     b. Frequency: _16.8 kHz_<br>
     c. PPR: _2500_ (or whatever your CPR value for your motor’s encoder is, divided by 4). So if your motor’s encoder’s CPR value is 10 000, set PPR to 2500.<br>
     d. Deselect _Absolute Encoder_ (not implemented yet).<br>
     e. Select _Use Z Index_.<br>
     f. Deselect _Reverse Encoder_.<br>
     g. Set the PID Controller settings as in the image below.<br>
     h. Click _Apply_ to save the settings to your controller device (temporary memory).<br>
     i. Click _Save_ to write the settings to your controller device’s EEPROM (permanent memory).<br>

![Hardware Tab Settings for AASD](https://i.ibb.co/LQwbVFX/hardware-tab-settings-aasd.png)

3. Display Dn017 on the AASD servo drive.
4. Keep your hands and any other objects clear from the wheelbase, and make sure the wheelbase motor is safely secured to a heavy desk (or rig).
5. Disengage the Estop button (engaging the motor).
6. The motor may spin in either direction. At this point, this is fine.
7. On the Base tab, click Calibrate.
8. The wheel should spin to the left, engage an end-point with a loud “clunk” sound, then it should spin to the right, again engage an end-point with a loud “clunk” sound. It will then spin to the left again, engage an end-point with less of a sound, and finally it will spin to the right and it should come to a stop.
9. There is currently a bug in the Configurator that reenables the Enable Encoder Position Correction in the Preferences screen. This bug may cause your wheel to continue spinning at this point. Therefore, you need to click on Setup again, click Preferences, and deselect Enable Encoder Position Correction. Click OK. If your wheel was spinning, it should stop now.
10. If your wheel is still spinning, engage the Estop button (to disengage the motor), then look at the Dn017 value on the servo drive. Disengage the Estop button and the wheel may continue spinning. Do this a few times and you may get the drive to stabilise at the correct “resting” voltage, with the wheel no longer spinning. If reengaging and disengaging doesn’t fix the spinning wheel after 5 attempts, move to the next step.
11. If you now see a new “resting” voltage on the servo drive’s display, change your Pn190 value accordingly. If you’re getting 0.19 on the display, set the Pn190 parameter to -190.
12. If your wheel is still spinning, you may need to further alter your Pn190 parameter on the servo drive. See the Troubleshooting section for help.
13. Go back to the Hardware tab and confirm that all settings are the same as you set them in the steps above. In some circumstances, these settings can change automatically. If that is the case, set them back to the correct values from above, click Apply and Save. This may also be a cause for a spinning wheel.
14. Go back to the Base tab, and after turning your wheel into a “Centered position”, click on the Centerize button.
15. In the Debug tab, the X value in the Wheel section should increase and decrease as you turn the wheel left and right. When you center the wheel, the X value should be 0.
16. Go back to the Base tab and set all the settings exactly like below. All User Effects should be turned off.
17. Click Apply. You should now be able to turn your wheel in either direction and you should feel the end stops with some force preventing you from going beyond them.
18. You may experience some strange behaviour now like the wheel pulling towards an end stop then bouncing there. This is normal.
19. Again on the Base tab, switch on the Spring User Effect, setting the Force to halfway and the Gain to about 10%. Click Apply.
20. Now you should be able to turn the wheel in either direction and the Spring effect will pull the wheel back towards center if you let it go. Try this and confirm that your wheel is working in “Desktop Mode”.
21. At this point your wheel may pull back towards center with the Spring effect, but your wheel will not “settle” in the center point. You may feel a “notch” at the center point that pushes your wheel away from center. This is fine and it disappears once a game takes over force feedback.

     a. If you want to fix this, you can reduce Pn188 from the initial value of 40 until you no longer feel this “notch” at the center point. You may need to take this down as low as 10. But you will see an impact in the Overall Force and Stop Force levels that will require other adjustments. Best to just leave this as is.

22. If the above is working, your controller is now able to correctly pass force feedback instructions to your servo drive and to the motor.
23. Before launching a game, go to the Windows Control Panel > Game Controllers and confirm that the VNMSim is visible, and that the X Axis changes as you turn the wheel.
24. You are now ready to fire up a game and test your wheel 
25. Take note that once running, the game takes over control of the force feedback commands sent to the wheel. Therefore, you will no longer feel User Effects (like “Spring”) that you set in the Configurator app.