The user manual for the AASD Servo Driver can be found [here](https://www.machsupport.com/forum/index.php?action=dlattach;topic=33543.0;attach=44811).

This reference table explains each of the parameters required for setup:

<table style="undefined;table-layout: fixed; width: 694px">
<colgroup>
<col style="width: 107px">
<col style="width: 231px">
<col style="width: 88px">
<col style="width: 268px">
</colgroup>
<thead>
  <tr>
    <th>Parameter / Function</th>
    <th>Description from User Manual</th>
    <th>Initial Value</th>
    <th>What this parameter/function does and when to change it</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Pn001</td>
    <td>Motor code</td>
    <td>Don’t change   </td>
    <td>This is the specific code for the motor that came paired with your driver. If you need to set this value (you should not have to), refer to page 46 of the user manual linked above to find the motor code of your motor.</td>
  </tr>
  <tr>
    <td>Pn002</td>
    <td>Control mode</td>
    <td>0<br></td>
    <td>“0” is torque mode (see page 47 of the user manual linked above). You should not need to change this parameter.</td>
  </tr>
  <tr>
    <td>Pn003<br></td>
    <td>Servo enabled</td>
    <td>0<br></td>
    <td>This setting means that the servo motor requires external input to be operated (input from the controller). You should not need to change this parameter.</td>
  </tr>
  <tr>
    <td>Pn018<br></td>
    <td>Take the encoder output pulse AB phase logic</td>
    <td>0<br></td>
    <td>It is not clear from the manual what this does, but 0 is the correct value and should not need to be changed.<br></td>
  </tr>
  <tr>
    <td>Pn051<br></td>
    <td>The motor running top speed limit</td>
    <td>1500<br></td>
    <td>This is the rated top speed of the motor based on the motor specs (see page 46 of the user manual linked aboev). You should not need to change this parameter.<br></td>
  </tr>
  <tr>
    <td>Pn053</td>
    <td>SigIn 2 port functional allocation</td>
    <td>18<br></td>
    <td>It is not clear from the manual what this does, but 18 is the correct value and should not need to be changed.<br></td>
  </tr>
  <tr>
    <td>Pn188<br></td>
    <td>Analog torque instruction smooth filtering time</td>
    <td>159<br></td>
    <td><br>The higher the value, the lower the high frequency noise but the slower the response speed. Requires experimentation to determine an acceptable response speed / high frequency noise balance.</td>
  </tr>
  <tr>
    <td>Pn189<br></td>
    <td>Analog torque instruction gain</td>
    <td>40<br></td>
    <td>The ratio between the input torque command and the output torque (in % per Volt or %/V). Default value is 30, meaning 10V of input torque becomes 3x at output.</td>
  </tr>
  <tr>
    <td>Pn190<br></td>
    <td>Analog torque instruction offset adjustment</td>
    <td>0<br></td>
    <td>This parameter can be used to balance the torque command input voltage. This is needed when the wheel spins left or right once setup. If spinning/pulling to the right, reduce this parameter. If to the left, increase this parameter.<br><br>If this parameter is not fixing the spinning wheel, use Fn007 (see below) to reset the reference voltage of the driver then reset this parameter and start again from 0.</td>
  </tr>
  <tr>
    <td>Pn191<br></td>
    <td>Simulation of torque command direction</td>
    <td>1<br></td>
    <td>This parameter determines in which direction the force will be applied to the wheel. Therefore, change this from 0 to 1 if force feedback operates in the wrong direction (if the wheel pushes away from center when driving 30kph+) or if the wheel spins in the direction of the endstops when reaching the endstop, instead of stopping at the endstop.<br></td>
  </tr>
  <tr>
    <td>Pn198<br></td>
    <td> Torque control speed limit</td>
    <td>120</td>
    <td>This the maximum RPM of your wheel and it determines how fast your wheel can rotate. Force feedback response works fine at 120RPM and it is safer than running a higher RPM because the higher this value is, the more dangerous your setup becomes if it starts spinning unexpectedly.</td>
  </tr>
  <tr>
    <td>Pn257<br></td>
    <td> Load moment of inertia ratio </td>
    <td>20</td>
    <td>This will increase inertial so maybe it may suppress such vibrations at straight, adjust to a value which you like.</td>
  </tr>
  <tr>
    <td>Fn007<br></td>
    <td>Simulation of torque command voltage correction</td>
    <td>N/A<br></td>
    <td>This function resets the reference voltage of the servo drive. Short pins 13 and 25 of the DB25 connector before executing this function. See page 34 of the user manual for instructions on how to run this function.</td>
  </tr>
  <tr>
    <td>Dn017</td>
    <td>Simulation speed reference voltage (V)</td>
    <td>N/A</td>
    <td>This display function shows the analog control voltage coming into the drive. When there are no forces being sent to the wheel, this should be zero, but in fact it never is. This “resting” voltage shown by Dn017 should be the value, in millivolts, of the offset parameter in Pn190. For example, when my wheel is centered with no forces enabled my Dn017 reads 0.22 (volts), I then set my Pn190 to -220 (mV) to offset this.</td>
  </tr>
</tbody>
</table>