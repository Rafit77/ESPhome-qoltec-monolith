# ESPhome-qoltec-monolith
Connect Qoltec Monolith to ESPhome and HomeAssistant

Project not used anymore, but maybe it will help someone.

Compatible devices: Qoltec Monolith 51913, 91914, 91915

This device has a port "remote", 6 pin RJ11 connetor.

It allows for reading status of this inverter.
  * has direct voltage battery (can be measured with voltage divider). WARTING, up to 15V!
  * send static status frame via RS232 every second. 5V levels, i used level shifter 5v->3.3V
  * 
I have no idea if it allows to set anything (like switch mode ECO / UPS).

pinout ... don't remember, need to check later
  1. GND
  2. Vbat  (voltage divider) ->  pin 33
  3.  RX? <-- level shifter -- pin D2
  4.  TX  --  level shifter --> pin 13 (rx)
  5.  ??
  6.  GND

## board

I used ESP32_devkit board, level shifter and 2 resistors for voltage divider.

I include my ESPhome config file that break down  recieved frame.

## protocol

You can check attached config for it.

fields ERR1 - 3 - no idea what are for, but when acu is below treshold, they are set to TRUE.

what can be read:
  * solar-on, main-on, battery-on, charge-on, bypass-on
  * mode USP | ECO
  * timmer ?
  *  voltage,
  *  amps,
  *  temperature ? (propably not)
