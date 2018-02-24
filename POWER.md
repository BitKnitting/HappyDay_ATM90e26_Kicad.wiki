<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/danger-diy-electricity.png" width="100"  />DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY.  KNOW THE RISKS.  IF YOU ARE WORKING ON THIS HARDWARE, YOU ARE DOING SO AT YOUR OWN RISK.

***
## 240VAC INCOMING
The intended homes for our Energy Monitor are [three-wire single-phase systems](https://learn.openenergymonitor.org/electricity-monitoring/ac-power-theory/use-in-north-america).  The power comes in through a 240VAC breaker: ![power coming in through breaker](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/NorthAmerica_home_wiring.png)
These are the labels L0, L1, and N on the schematic:
![120VAC coming in from transformer](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/240VAC_in_from_transformer.png)
***
## 3.3VDC
The ATM90e26's and the Feather use 3.3VDC power.  To get 3.3VDC power, one of the L Lines and the N line acts as input into an SMPS - [the RAC03-3.3SGA AC/DC Power supply](https://www.recom-power.com/pdf/Powerline-AC-DC/RAC03-GA.pdf):![RAC03-3.3SGA AC/DC Power supply part of Kicad schematic.](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/RAC03-3.3SGA.png)  
As we read [Skippy’s Random Ramblings](https://skippy.org.uk/quick-look-at-the-hlk-pm01/), we decided on the RAC03-3.3SGA.  The SMPS had passed the "important" safety tests (discussed in [this video](https://www.digikey.com/en/ptm/c/cui-inc/power-supply-safety-standards-agencies-and-marks)).  
  
The values for the capacitors come from [the RAC03-GA data sheet](https://www.recom-power.com/pdf/Powerline-AC-DC/RAC03-GA.pdf):
![RAC03-3.3V Caps from datasheet](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/RAC03-caps-from-datasheet.png)
  
If all is well, the green LED lights up.  

