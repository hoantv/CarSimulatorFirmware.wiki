**IMPORTANCE**
 You must isolate your encoder and your servo by using optocoupler if you use AC servo, for example with PC817:

`                                                    5V (STM32)`
                                                     `|`
                                                     `|`
                                                `|Resitor 1K|`
                                                     `|`
                                                     `|`
 `A +  ----> PIN1 PC817 ------------PIN4 PC817 ----------------> PA0`


 `A -  ----> PIN1 PC817 ------------PIN3 PC817 ----------------> GND (STM32).`

`Same as B+/B- and Z+/Z-`