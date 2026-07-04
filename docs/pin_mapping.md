# ESP32 To BU03 Pin Mapping

| Function | ESP32 GPIO | BU03 Pin | Notes |
|---|---:|---|---|
| MOSI | GPIO 23 | MOSI | SPI |
| MISO | GPIO 19 | MISO | SPI |
| SCLK | GPIO 18 | SCLK | SPI |
| CSN | GPIO 5 | CSN | Active low |
| RSTN | GPIO 39 | RSTN | Active low reset |
| IRQ | GPIO 36 | IRQ | Input to ESP32 |
| 3V3 | 3.3 V | VCC | Rail must support UWB current |
| GND | GND | GND | Common ground |

Updated file from the Momentum Robotics schematic.
