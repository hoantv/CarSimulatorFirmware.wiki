Images hasn't been implemented yet. Connection as the following:
1. Encoders:
  A+ -> pin 1 opto
  A- -> Pin 2 opto
  Pin 3 -> GND STM32
  PIN 4 -> Pull up 5v stm32

same as B+, B-, Z+, Z-

2. Built-in DAC

2.1. Mige (use PWM+-)

   Pin 19 -> PA4

   Pin 20 -> PA5

   Pin 23 -> GND 

2.2. AASD (use PWM/Dir)

   Pin 25 -> PA4

   Pin 13 -> GND

   DI 7 -> PE11
