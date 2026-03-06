Best working st7789 setup for esp32 s3

Download TFT_eSPI library in Arduino IDE and go to your Arduino library folder.Open TFT_eSPI folder.Change already existing User_Setup.h file with this.

You must connect your st7789 to this pins:

MOSI (SDA)	13	
SCLK (SCL)	12
DC (RS)	15
RST (RES)	9	
BL (Backlight)	14
