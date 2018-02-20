<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/danger-diy-electricity.png" width="100"  />DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY.  WE WILL NOT BE RESPONSIBLE FOR ANY DAMAGE OR LOSS.

***

The ATM90e26's and the Feather use 3.3VDC power.  To get to 3.3VDC power, 120VAC goes through [the RAC03-3.3SGA AC/DC Power supply](https://www.recom-power.com/pdf/Powerline-AC-DC/RAC03-GA.pdf):![RAC03-3.3SGA AC/DC Power supply part of Kicad schematic.](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/RAC03-3.3SGA.png)

***
If all is well, the green LED lights up.  The next step is to isolate the DC power used by the atm90e26's from the microcontroller using the [CME0303S3C](https://power.murata.com/data/power/ncl/kdc_cme.pdf) [chip]( https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/cme0303S3C.png)
![cme0303S3C](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/cme0303S3C.png)  
When testing the power value of 3.3_REG_A without a load, we received a value of 5.2VDC.  Then a kind person on Reddit noted the data sheet states (p. 6):  *The minimum load to meet datasheet specification is 10% of the full rated load across the specified input voltage range. Lower than 10% minimum loading will result in
an increase in output voltage, which may rise to typically double the specified output voltage if the output load falls to less than 5%*.  It is a Happy Day when the unexpected becomes the expected through learning.