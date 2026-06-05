# ST7789 ESP32-S3 Display Configuration Setup

> **Note:** This is a lightweight hardware configuration setup for ESP32-S3 and ST7789 displays.

This repository contains the optimal configuration header file (`User_Setup.h`) for interfacing ESP32-S3 microcontrollers with ST7789 TFT display controllers using the **TFT_eSPI** library.

---

## 🛠 Setup Instructions

1. Install the **TFT_eSPI** library via the Arduino IDE Library Manager.
2. Navigate to your local Arduino libraries folder and open the `TFT_eSPI` directory.
3. Replace the default `User_Setup.h` file with the configuration provided in this repository.

---

## 🔌 GPIO Pin Connections

Connect your ST7789 TFT display to the ESP32-S3 board using the following pin map:

| Display Pin | ESP32-S3 GPIO | Function |
|---|---|---|
| **SDA (MOSI)** | `GPIO 13` | SPI Data |
| **SCL (SCLK)** | `GPIO 12` | SPI Clock |
| **RS (DC)** | `GPIO 15` | Data / Command Selection |
| **RES (RST)** | `GPIO 9` | Reset |
| **BL (Backlight)** | `GPIO 14` | Backlight control |

---

## License
This project is licensed under the MIT License.
