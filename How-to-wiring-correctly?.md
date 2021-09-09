**IMPORTANCE: You must connect as bellow to make the firmware work properly.**

**Encoder**

Pull up with 1k resistor.


 A ------> PA0

 B ------> PA1

 Z ------> PA2

Check the direction of the wheel on debug tab. When it turns left, xAxis descrease and vice versa. If not, exchange Pa0 and pa1
**Internal DAC**

1. PA4 for using one analog(PWM/DIR, 0..50..100), PE11 use as DIR with PWM/DIR mode

2. PA4, PA5 for using 2 analog(PWM+-)
**External DAC MCP4922**
wiring like the shematic in page 27
https://ww1.microchip.com/downloads/en/devicedoc/22250a.pdf

PB12 - CS MCP
PB13 - SCK MCP
PB14 - LDAC MCP
PD15 - SDI MCP

**PWM**

1. PE9 for using one PWM(PWM/DIR, 0..50..100), From V1 PE8 replaces PE11 as DIR. With 0..50..100, you can use PE7 to active servo to prevent the servo rotate from 0 torque command.

2. PE9, PE11 for using 2 analog(PWM+-)

**Analog**

PC0,1,2,3

**Button**

matrix 5*5
column PD0,1,2,3,4
row PE0,1,2,3,4.

**FFB bar**

PC9: WS2812B x 2

**LCD**

not yet impletmented

**Interact with AC servo**

not yet impletmented


**IMPORTANCE**

 You must isolate your STM32 and your servo by using optocoupler if you use AC servo, for example with PC817:
```
                                                    5V (STM32)
                                                     |
                                                     |
                                                   R1000
                                                     |
                                                     |
 A +  —-R330---> PIN1 PC817 ------------PIN4 PC817 ----------------> PA0


 A -  —-R330---> PIN2 PC817 ------------PIN3 PC817 ----------------> GND (STM32).

Same for B+/B- and Z+/Z- (3 x PC817 are needed in total).
```
