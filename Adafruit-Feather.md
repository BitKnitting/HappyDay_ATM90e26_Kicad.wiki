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
![RFM9X SPI pins](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/SPI_pins_RFM9X.png) 
#### Care When Using SPI
[Adafruit's pinout documentation for the RFMX Feathers](https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module/pinouts#rfm-slash-semtech-radio-module) notes:  
**The CS pin (#8) does not have a pullup built in so be sure to set this pin HIGH when not using the radio!**
  
## Firmware
We are using Circuit Python.  Steps we took to install on our Feather:
* Plug the Feather into our Mac's USB port. **NOTE: DO NOT PLUG THE FEATHER INTO THE ENERGY MONITOR**
* Download [the latest stable build of Circuit Python](https://github.com/adafruit/circuitpython/releases).  We used 2.2.3.  **Note: We are testing with a Feather RFM69 since it was "laying around."**
* Put the Feather in Boot mode and install CircuitPython on the Feather using [BOSSA](https://github.com/shumatech/BOSSA).
* Restart the Feather.
* At this point in time, the amount of Flash on the Feather is limited.  Because the Mac OS's File Finder adds a bunch of "goo files," it is a good idea to stop the Mac from this madness:
```
ls -l /Volumes  
mdutil -i off /Volumes/CIRCUITPY  
cd /Volumes/CIRCUITPY  
rm -rf .{,_.}{fseventsd,Spotlight-V*,Trashes}  
mkdir .fseventsd  
touch .fseventsd/no_log .metadata_never_index .Trashes 
```
* create a lib directory on the CIRCUITPY volume:  
`mkdir /Volumes/CIRCUITPY/lib`
* follow the [SPI test](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/wiki/SPI-Test) steps.








Feather.  As of this writing, CircuitPython does not support Lora communication.  

Our goal is to be able to plug-in either:
* [LoRa Feather](https://cdn-learn.adafruit.com/assets/assets/000/046/255/large1024/feather_Feather_M0_RFM95_v1.2-1.png)
* [Feather Huzzah](https://cdn-learn.adafruit.com/assets/assets/000/046/249/large1024/adafruit_products_Huzzah_ESP8266_Pinout_v1.2-1.png)  
## SPI Pins
Both feathers use the same pins for MISO, MOSI, and SCK.  The Huzzah is the least flexible in pins that can be used for
  
The PCB has holes laid out for an Adafruit feather:
![Feather on PCB](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/Feather_on_PCB.jpg)  
  
Here is an image of the pin out from the schematic:
![Feather pins from Schematic](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/Feather_pins_Schematic.png)
***
# Feather SPI TEST
## Circuit Python
We used [Circuit Python](https://github.com/adafruit/circuitpython/releases) to test sending / receiving from the Feather to the atm90e26.  The install steps include:
* Download the latest stable bin.  We downloaded 2.2.3.
* Put the Feather in Boot mode and install CircuitPython on the Feather using [BOSSA](https://github.com/shumatech/BOSSA).
* Restart the Feather.  
* At this point in time, the amount of Flash on the Feather is limited.  Because the Mac OS's File Finder adds a bunch of "goo files," it is a good idea to stop the Mac from this madness:
  *  ls -l /Volumes  
mdutil -i off /Volumes/CIRCUITPY  
cd /Volumes/CIRCUITPY  
rm -rf .{,_.}{fseventsd,Spotlight-V*,Trashes}  
mkdir .fseventsd  
touch .fseventsd/no_log .metadata_never_index .Trashes 
* create a lib directory on the CIRCUITPY volume:
'''mkdir /Volumes/CIRCUITPY/lib'''
* Use the command line (NOT the finder) to copy files with these easy-to-forget commands:  
cp -X foo.mpy /Volumes/CIRCUITPY  
cp -rX folder_to_copy /Volumes/CIRCUITPY   
## Circuit Python Libraries  
Two libraries are needed:
* spi_device.mpy 
* HappyDay_atm90e26.mpy  
The libries can be found at [this GitHub location](https://github.com/BitKnitting/HappyDay_ATM90e26_CircuitPython).   
  
Copy the files  into the /lib folder of the /Volumes/CIRCUITPY:  
mkdir /Volumes/CIRCUITPY/lib  
cp -X spi_device.mpy /Volumes/CIRCUITPY/lib  
cp -X HappyDay_ATM90e26.mpy /Volumes/CIRCUITPY/lib  
## Test app
We copied [simpletest.py](https://github.com/BitKnitting/HappyDay_ATM90e26_CircuitPython/blob/master/simpletest.py):  
cp -X simpletest.py /Volumes/CIRCUITPY/main.py  
renaming the file main.py so that it will run on boot.
We ran  as [a saleae logic analyzer](https://www.saleae.com/) captured the SPI traffic.
***
![Logic analyzer error](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/Logic_analyzer_error.png)

  


 

  
