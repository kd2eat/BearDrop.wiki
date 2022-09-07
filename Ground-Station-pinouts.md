# Ground Station Pinouts

## Pins (ESP32 LoRa)
| Pin | Payload Function | Notes | | Pin | Payload Function | Notes |
| --- | --- | --- | --- | --- |--- | --- |
| GND | | | | GND | | 
| 5v0 | | | | 3v3 | |
| Vext | Unavailable | | | 3v3 | | |
| Vext | Unavailable | | | 36 | Unavailable | Doesn't Work |
| Rx | Unavailable | | | 37 | Unavailable | Doesn't Work |
| Tx | Unavailable | | | 38 | Unavailable | Doesn't Work |
| RST | Unavailable | | | 39 |Unavailable | Doesn't Work |
| 0 | Buzzer switch| | button | 34 | Unavailable | LoRa DI02 | 
| 22 | Buzzer LED | | |35 | Unavailable | LoRa DIO1 | 
| 19 | Unavailable | LoRa_MISO | | 32 | Drop Switch | | 
| 23 | Payload Cut Switch| | | 33 | Lock Safety Switch |  |
| 18 | Unavailable | LoRa_CS | | 25 | Payload Cut LED | Integrated Board LED | 
| 5 | Unavailable | LoRa_SCK  | | 26 | Unavailable | LoRa_DIO0 | 
| 15 | Unavailable | OLED_SCL | | 27 | Unavailable | LoRa_MOSI |
| 2 | WiFi Status (white) LED | | | 14 | Unavailable | LoRa_RST |
| 4 | Unavailable | OLED_SDA | | 12 | Dropped (Blue) LED | No Pull-up |
| 17 | Safety (red) LED | | | 13 | Poor Connection (yellow) LED | |
| 18 | Unavailable | OLED_RST | | 21 | Unavailable | Vext Control |

## LED Usage
* White - "WiFi Status" - Lights solid if we do NOT have a WiFi connection
* Red - "Safety Drop Lock" - On Solid when the payload has locked out dropping
* Blue - "Dropped" - On solid when payload indicates payload has been dropped
* Yellow - "Poor connection" - On solid when no payload packets have been received for 3 seconds or more