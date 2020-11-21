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

3. Display the Dn017 value on the AASD servo drive.
4. Keep your hands and any other objects clear from the wheelbase, and make sure the wheelbase motor is safely secured to a heavy desk (or rig).
5. Disengage the Estop button (engaging the motor).
6. The motor may spin in either direction. At this point, this is fine.
7. On the _Base_ tab, click _Calibrate_. Refer to the [Functionality Overview](https://github.com/hoantv/CarSimulatorFirmware/wiki/Functionality-Overview) for what the Calibrate function does.

![Base Tab](https://i.ibb.co/BBSMzzC/base-tab.png)

8. When calibrating, the wheel should spin to the left, engage an end-point with a loud “clunk” sound, then it should spin to the right, again engage an end-point with a loud “clunk” sound. It will then spin to the left again, engage an end-point with less of a sound, and finally it will spin to the right and it should come to a stop (or it may continue spinning if you have an issue with your voltage offset Pn190, which we will resolve further down).
9. There is currently a bug in the Configurator that reenables the _Enable Encoder Position Correction_ in the _Preferences_ screen. This bug may cause your wheel to continue spinning at this point. Therefore, you need to click on _Setup_ again, click _Preferences_, and deselect _Enable Encoder Position Correction_. Click _OK_. If your wheel was spinning, it should stop now.
10. If your wheel is still spinning, engage the Estop button (to disengage the motor), then look at the Dn017 value on the servo drive. Disengage the Estop button and the wheel may continue spinning. Do this a few times and you may get the drive to stabilise at the correct “resting” voltage, with the wheel no longer spinning. If reengaging and disengaging doesn’t fix the spinning wheel after 5 attempts, move to the next step.
11. If you now see a new “resting” voltage on the servo drive’s display, change your Pn190 value accordingly. If you’re getting 0.19 on the display, set the Pn190 parameter to -190. This should stop your wheel spinning (as soon as you apply the new Pn190 value on the servo drive).
12. If your wheel is still spinning, you may need to further alter your Pn190 parameter on the servo drive. See the [Troubleshooting](https://github.com/hoantv/CarSimulatorFirmware/wiki/FAQ-&-Troubleshooting) section for help.
13. Go back to the _Hardware_ tab and confirm that all settings are the same as you set them in the steps above. In some circumstances, these settings can change automatically (also a bug). If that is the case, set them back to the correct values from above, click Apply and Save. This may also be a cause for a spinning wheel.
14. Go back to the _Base_ tab, and after turning your wheel into a “centered position”, click on the _Centerize_ button. This will mark the correct "center" of the wheel.
15. In the _Debug_ tab, the X value in the _Wheel_ section should increase and decrease as you turn the wheel left and right. When you center the wheel, the _X_ value should be 0. Turning right will increase the value (positive), turning left will decrease the value (negative). If you are seeing the opposite, you may need to switch on _Reverse Encoder_ in the _Hardware_ tab (remember to click _Apply_ and _Save_ if making a change in the _Hardware_ tab).
16. Go back to the _Base_ tab and set all the settings exactly like below. Note that all User Effects should be turned off.

![Base Tab Initial Settings](https://i.ibb.co/fk7V29m/base-tab-initial-settings.png)

17. Click _Apply_. You should now be able to turn your wheel in either direction and you should feel the end stops with some force preventing you from going beyond them.
18. You may also experience some strange behaviour now like the wheel pulling towards an end stop then bouncing there. This is normal.
19. Again on the _Base_ tab, switch on the _Spring_ User Effect, setting the _Force_ to halfway and the _Gain_ to about 10%. Click _Apply_.
20. Now you should be able to turn the wheel in either direction and the Spring effect will pull the wheel back towards center if you let it go. Try this and confirm that your wheel is working in “Desktop Mode”.
21. At this point your wheel may pull back towards center with the Spring effect, but your wheel may not “settle” in the center point. You may feel a “notch” at the center point that pushes your wheel away from center. This is fine and we will fix this shortly. (TD: Add a fix for this issue).

     a. If you want a quick fix for this "center notch" issue, you can reduce Pn188 from the initial value of 40 until you no longer feel this “notch” at the center point. You may need to take this down as low as 10. But you will see an impact in the Overall Force and Stop Force levels that will require other adjustments. Best to just leave this as is. (TD: Remove this once the correct fix is found).

22. If the above is working, your controller is now able to correctly pass force feedback instructions to your servo drive and to the motor.
23. Before launching a game, go to the Windows Control Panel > Game Controllers and confirm that the VNMSim controller is visible, and that the X Axis changes as you turn the wheel.

![VNMSim Controller in Game Controllers](https://i.ibb.co/m4NzjTF/vnmsim-game-controllers.png)

24. You are now ready to fire up a game and test your wheel. Your game may be listed in the Game-Specific Config section in the menu on the right. Follow those instructions (if available) for best results.
25. Take note that once running, the game takes over control of the force feedback commands sent to the wheel. Therefore, you will no longer feel User Effects (like “Spring”) that you set in the Configurator app.