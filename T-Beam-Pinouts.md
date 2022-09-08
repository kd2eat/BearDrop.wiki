# T-Beam Pinouts

## Pins
| Pin | Payload Function | Notes | | Pin | Payload Function | Notes |
| --- | --- | --- | --- | --- |--- | --- |
| VIN | | | | LORA_IO2 | Unavailable | 
| GND | | | | LORA_IO1 | Unavailable |
| GPIO2 | Available - Configured as servo for camera switch | No Pull-ups | | 3v3 | | |
| GPIO13 | Cutdown | | | GPIO21 | OLED_SDA_3v3 | |
| GPIO14 | Temp Sensor | | | GPIO22 | OLED_SCL_3v3 | | 
| GPIO25 | Voltage Divider | DAC | | GND | | | 
| GPIO33 | Unavailable | LoRa HPDIO1 - 2.2k resistor | | 3v3 | | | 
| GPIO32 | Unavailable | LoRa HPDIO2- 2.2k resistor | | GND | | | 
| GPIO35 | Unavailable | PMU IRQ | | GPIO0 | Buzzer | | 
| GPIO15 | Parachute Cutdown | | | GPIO4 | Blue LED | Built-in Red LED | 
| RESET | Unavailable | | | GPIO23 | Unavailable | LoRa Reset |
| SVN | Unavailable | | | RXD | GPS | | 
| SVP | Unavailable | | | TXD | GPS | | 

## LED Usage
* Green - "One HZ LED" - flashes while software active
* Red - "GPS LED" - off=no_time, blink=has_time, solid=has_lock
* Blue - "Received Data" - Toggles as packets are received from the ground station
