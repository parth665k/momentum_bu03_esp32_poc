# ESP32 To BU03 Pin Mapping

GPIO numbers come from `components/uwb_poc/include/uwb_poc_config.h`. BU03 pin
numbers come from the BU03 specification (V1.1.1, section 4).

| Function | ESP32 GPIO | BU03 pin | Notes |
|---|---:|---|---|
| CSN | 5 | 17 (CSN) | SPI chip select, active low |
| MOSI | 23 | 18 (MOSI) | SPI data to the module |
| MISO | 19 | 19 (MISO) | SPI data from the module |
| SCLK | 18 | 20 (CLK) | SPI clock, 8 MHz (2 MHz during init) |
| RSTN | 27 | 3 (RSTN) | Active low. Driven low only, then released. Do not drive it high |
| IRQ | 34 | 22 (IRQ / GPIO8) | Input to the ESP32, rising edge. GPIO34 is input-only with no internal pulls |
| VDD | 3.3 V | 5 | |
| VCC | 3.3 V | 6, 7 | Supply must support >= 200 mA peak |
| GND | GND | 8, 16, 24 | Common ground with the ESP32 |
| WAKEUP | GND | 2 | Ground it if unused |
| EXTON | not connected | 1 | |
| NC | not connected | 21, 23 | |

## Notes

- The IRQ wire from BU03 pin 22 to ESP32 GPIO34 is **required** for the
  interrupt-driven ranging task. Without it the task falls back to its 50 ms
  wait guard on every event.
- The BU03 specification recommends an external 100 kOhm pull-down on IRQ if the
  line must stay defined while the module is in SLEEP or DEEPSLEEP.
- The module I/O is 3.3 V. The ESP32 is 3.3 V, so no level shifting is needed.
- Keep the ceramic antenna area free of metal (specification section 6.5).
