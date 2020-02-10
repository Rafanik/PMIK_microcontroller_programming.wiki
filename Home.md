# Door alarm with GSM module 
Project created during the subject - programming microcontrollers in C. 
## Main functions
* Alarm is turned on when door is opened unauthorized - correct PIN-code is not typed
* Alarm generates acoustic signal and sends an sms to the alarm owner
* It is possible to generate "one-time" PIN - owner have to send a telephone number of the user. After a while this user would receive "one-time" PIN
* Date and time displayed on the LCD is actualized using GSM - module
## Hardware
* STM32 F411RE-Nucleo
* Buzzer
* Magnetic (reed) switch
* 4x3 Matrix Keyboard
* LCD with HD44780 driver
* SIM800L GSM Module
* UART-USB Converter
* RTC (built-in uC)
## Software
* STCubeIDE integrated with CubeMX
* Doxygen
