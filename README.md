# st7789_esp32_s3

Optimal configuration setup for ESP32-S3 and ST7789 displays using the TFT_eSPI library.

## How it Works
Interfaces ESP32-S3 microcontrollers with ST7789 TFT display controllers. The provided `User_Setup.h` file configures the TFT_eSPI library by defining pin assignments, clock frequencies, and color formats for stable and fast screen rendering.

## Tech Stack
- **Languages/Frameworks:** C++
- **Services/Libraries:** TFT_eSPI Library, Arduino IDE
- **Infrastructure:** ESP32-S3, ST7789 TFT Display

## Local Setup
1. Install the `TFT_eSPI` library via the Arduino IDE Library Manager.
2. Locate the library folder in your Arduino directory.
3. Replace the default `User_Setup.h` file with the one provided in this repository.
4. Reference the pin connections:

| Display Pin | ESP32-S3 GPIO | Function |
|---|---|---|
| SDA (MOSI) | GPIO 13 | SPI Data |
| SCL (SCLK) | GPIO 12 | SPI Clock |
| RS (DC) | GPIO 15 | Data / Command Selection |
| RES (RST) | GPIO 9 | Reset |
| BL (Backlight) | GPIO 14 | Backlight Control |

## License
MIT
