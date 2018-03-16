<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/danger-diy-electricity.png" width="100"  />DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY. KNOW THE RISKS. IF YOU ARE WORKING ON THIS HARDWARE, YOU ARE DOING SO AT YOUR OWN RISK.
***
# Feather as the Microcontroller
This image shows the circuit surrounding the headers where the Feather is inserted on the energy monitor:![Feather Headers](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/Feather_Headers_on_schematic.png)  
 



will work with either the Adafruit Feather [Huzzah](https://cdn-learn.adafruit.com/assets/assets/000/046/249/large1024/adafruit_products_Huzzah_ESP8266_Pinout_v1.2-1.png)  or [LoRa](https://cdn-learn.adafruit.com/assets/assets/000/046/255/large1024/feather_Feather_M0_RFM95_v1.2-1.png) to send/receive energy readings from the two atm90e26's.   
**CHALLENGE: CircuitPython currently does not have a LoRa library.**  
* Wait a minute...what's this? [adafruit-circuitpython-feather_m0_rfm9x](https://github.com/adafruit/circuitpython/releases/)   
  
**CHALLENGE: TBD: LoRa gateway for the Raspberry Pi.**
# SPI
We talk to the atm90e26 using SPI. 
## CS Pins
The pins chosen are based on the layouts of the Feather Huzzah and Feather LoRa.  We want to "plug and play" either the Feather Huzzah or the Feather LoRa.  This is the reason for the CS pin choices in the above portion of the schematic.  
The choices of pins for CS 0 and CS 1 are limited by the Huzzah.  
### Feather Huzzah Pins
The only pins available on the Huzzah are pins 2, 15, and 0  
(NOTE: There is a trade-off using pin 0 and pin 2.  Pin 0 is also mapped to the red LED).
  ![Huzzah SPI Pins](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/SPI_pins_HUZZAH.png)

### Feather RFM9x and RFM69 Pins
### Care When Using SPI
**Important!** [Adafruit's pinout documentation for the RFMX Feathers](https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module/pinouts#rfm-slash-semtech-radio-module) notes:  
![RFM9X SPI pins](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/SPI_pins_RFM9X.png) 

**The CS pin (#8) does not have a pull-up built in so be sure to set this pin HIGH when not using the radio!**
## MISO, MOSI, SCLK Pins
These pins are identical on both the Huzzah and the RFM9X/69.
![MISO, MOSI, SCKL pins on Feather](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/Feather_MISO_MOSI_SCKL.png)
* MISO - 4th pin from the bottom left side.
* MOSI - 5th pin up.
* SCKL - 6th pin up.
## Polarity and Phase
(NOTE: We found [Elliot Williams' Hackaday article on SPI](https://hackaday.com/2016/07/01/what-could-go-wrong-spi/) to be useful).
The SPI diagram from the [atm90e26 datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-46002-SE-M90E26-Datasheet.pdf) section 4.1.1:
![SPI MODE ATM90E26](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/ATM90E26_SPI_FIGURE_3.png)
SCLK idles HIGH, transitioning to LOW when the CS pin is set to LOW.  The CS pin is set to LOW when data is to be transferred by MISO/MOSI.  This means the ATM90E26 has POLARITY = 1.   
  
As [noted by Elliot](https://hackaday.com/2016/07/01/what-could-go-wrong-spi/), phase describes whether the data is going to be read on the first clock transition (phase = 0) or the second (phase = 1). 

Using a table Elliot had in his article:
![Elliot's SPI table from Hackaday article](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/SPI_CPOL_CPHA_FROM_HACKADAY_ARTICLE.png)
  
Phase=1 is used by ATM90E26 SPI transmission.  
  
POLARITY = 1, PHASE = 1 -> ATM90E26 SPI transmission used SPI mode 3.


  
