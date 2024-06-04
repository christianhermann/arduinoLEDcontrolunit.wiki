![20240604_112505](https://github.com/christianhermann/arduinocontrolunit/assets/89738195/1f36586d-8257-407d-bfda-e5a7f15f2912)

The Arduino main unit consists of an Arduino Mega 2560, two LTC2465 Digital-to-analog converter, a DSUB25 plug and a 4pin plug.     
It is powered either through USB or a 7-12V power supply and connected via USB to the computer.

***

### Arduino pin functions
Arduino Pin 23,25,27,29,31,33,35,37&ensp;&ensp;&ensp;&ensp;==> On/Off     

Arduino Pin 22,24,26,28,30,32,34,36&ensp;&ensp;&ensp;&ensp;==> Frequency modulation (FM) On/Off   
  
Arduino Pin 4,5,6,7,8,9,10,11 (all PWM)&ensp;  ==> Intensity      

Arduino Pin A14,A15 (analog pins)&ensp;&ensp;&ensp;&ensp;&ensp;==> Analog Input/Digital Output
***

### DSUB25 plug pinlayout
DSUB25 Pin 1-8&ensp;&ensp; <=> Arduino Pin 23,25,27,29,31,33,35,37     

DSUB25 Pin 9-16 &ensp;<=> Arduino Pin 4,5,6,7,8,9,10,11 (all PWM)  
   
DSUB25 Pin 17-25 <=> Arduino Pin 22,24,26,28,30,32,34,36, GND      

***

### 4pin plug pinlayout
4pin Pin 1&ensp;&ensp; <=> Arduino Pin A14      

4pin Pin 2-3 <=> Arduino Pin GND     

4pin Pin 4&ensp;&ensp; <=> Arduino Pin A15     
