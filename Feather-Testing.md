## Can an RFM69HCW Featherwing Talk to the ATM90E26?
Our design is based on  Whatnick's [ATM90E26 FeatherWing](https://www.tindie.com/products/whatnick/atm90e26-featherwing/).  Whatnick's design assumes a Feather Huzzah.  We have not tested with an RFM69HCW Feather.  This test will let us know if there are any challenges using an RFM69HCW instead of the Huzzah Feather for our microcontroller.
***
**IMPORTANT!** [Adafruit's pinout documentation for the RFMX Feathers](https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module/pinouts#rfm-slash-semtech-radio-module) notes:  
**The CS pin (#8) does not have a pull-up built in so be sure to set this pin HIGH when not using the radio!**
***
Hardware: Feather M0 RFM69HCW + Whatnick's [ATM90E26 FeatherWing](https://www.tindie.com/products/whatnick/atm90e26-featherwing/)  
### Setup: CS0  
Make sure the CS pin is set up correctly.  This gets confusing because the ATM90E26 Featherwing is targeted for the Huzzah.  As we noted in [our discussion about Feathers](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/wiki/Adafruit-Feather), the Huzzah is restricted on what pins can be used for CS.  The ATM90E26 further restricts this via a jumper on the back.  For testing, we used the ATM90E26 Featherwing with CS jumpered to use pin 15 on the Huzzah.  Pin 15 corresponds to pin 10 on the RFM69HCW Feather.  The energy monitor's schematic shows this pin is used for CS 0.
### Setup: CircuitPython
* Follow [the CircuitPython install instructions](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/wiki/Firmware)
* Open up a screen.
  * Open a terminal window.  Find the connected feather using the command `ls /dev/tty.usb*`
  * use the connected feather's device name in the screen command, eg.: `$ screen /dev/tty.usbmodem1411 -baudrate:115200`
* Get to the REPL prompt.
* Paste the contents of [simpletest.py](https://github.com/BitKnitting/HappyDay_ATM90e26_CircuitPython/blob/master/simpletest.py) into REPL.
### Results
With just the ATM90E26 Featherwing and RFM69HCW Feather, we received the following: `system status: 0x0 meter status: 0x0`  

YIPPEE!  The Featherwing talks to the RFM69HCW over SPI.
IMPORTANT: 
