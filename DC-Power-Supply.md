<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/danger-diy-electricity.png" width="100"  />DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY.  KNOW THE RISKS.  IF YOU ARE WORKING ON THIS HARDWARE, YOU ARE DOING SO AT YOUR OWN RISK.

***
## INCOMING
The intended homes for our Energy Monitor are [three-wire single phase systems](https://learn.openenergymonitor.org/electricity-monitoring/ac-power-theory/use-in-north-america).  The power comes in through a 240VAC breaker: ![power coming in through breaker](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/NorthAmerica_home_wiring.png)
These are the labels L0, L1, and N on the schematic:
![120VAC coming in from transformer](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/240VAC_in_from_transformer.png)
***
## SMPS
The ATM90e26's and the Feather use 3.3VDC power.  To get 3.3VDC power, one of the L Lines and the N line acts as input into a SMPS - [the RAC03-3.3SGA AC/DC Power supply](https://www.recom-power.com/pdf/Powerline-AC-DC/RAC03-GA.pdf):![RAC03-3.3SGA AC/DC Power supply part of Kicad schematic.](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/RAC03-3.3SGA.png)  
As we read [Skippy’s Random Ramblings](https://skippy.org.uk/quick-look-at-the-hlk-pm01/), we decided on the RAC03-3.3SGA.  The SMPS had passed the "important" safety tests (discussed in [this video](https://www.digikey.com/en/ptm/c/cui-inc/power-supply-safety-standards-agencies-and-marks)).  
  
The values for the capacitors come from [the RAC03-GA data sheet](https://www.recom-power.com/pdf/Powerline-AC-DC/RAC03-GA.pdf):
![RAC03-3.3V Caps from datasheet](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/RAC03-caps-from-datasheet.png)
  
If all is well, the green LED lights up.  
***
## Isolate ATM90E26 3.3VDC from Feather 3.3VDC
The next step is to isolate the DC power used by the atm90e26's from the microcontroller using the [CME0303S3C](https://power.murata.com/data/power/ncl/kdc_cme.pdf) chip.
![cme0303S3C](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/cme0303S3C.png)  
## Testing Without a Load
When testing the power value of 3.3_REG_A without a load, we received a value of 5.2VDC.  Then a kind person on Reddit noted the data sheet states (p. 6):  *The minimum load to meet datasheet specification is 10% of the full rated load across the specified input voltage range. Lower than 10% minimum loading will result in
an increase in output voltage, which may rise to typically double the specified output voltage if the output load falls to less than 5%*.  It is a Happy Day when the unexpected becomes the expected through learning.
## Debugging
### Fixed: (2/21/2018) - Found a short.  Took off the ATM90E26:
![ATM96E26 chip removed from PCB](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/atm90e26_short_circuit_solder.png)
***
Which is this section of the layout:  
![PCB Layout - first pins of the ATM90E26](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/PCB_Layout_first_atm90e26_pins.png) 
  
We put on too much soldering paste when we reflowed the chip onto the PCB.