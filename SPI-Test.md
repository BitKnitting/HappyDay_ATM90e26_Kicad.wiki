<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/danger-diy-electricity.png" width="100"  />DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY. KNOW THE RISKS. IF YOU ARE WORKING ON THIS HARDWARE, YOU ARE DOING SO AT YOUR OWN RISK.
***

We used [Circuit Python](https://github.com/adafruit/circuitpython/releases) to test sending / receiving from the Feather to the atm90e26.  Install steps are given in the [Getting Readings page](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/wiki/Getting-Readings).
## Circuit Python files
The files to copy onto the Feather include:
* Test app - simpletest.py
* SPI device library 
* ATM90E26 library 
  * [This blog post](https://bitknitting.wordpress.com/2017/10/31/using-circuit-python-on-the-feather-huzzah/) details our ATM90E26 Circuit Python library.   
   
All files can be found at [this GitHub site](https://github.com/BitKnitting/HappyDay_ATM90e26_CircuitPython)
  
  
```
cp -X spi_device.mpy /Volumes/CIRCUITPY/lib  
cp -X HappyDay_ATM90e26.mpy /Volumes/CIRCUITPY/lib  
cp -X simpletest.py /Volumes/CIRCUITPY/main.py
```
** *NOTE: copied simpletest to main so that the script will run when the Feather is rebooted.* **
## Logic Analyzer
We set up [a saleae logic analyzer](https://www.saleae.com/) to capture the SPI traffic.
We copied [simpletest.py](https://github.com/BitKnitting/HappyDay_ATM90e26_CircuitPython/blob/master/simpletest.py):  
cp -X simpletest.py /Volumes/CIRCUITPY/main.py  
renaming the file main.py so that it will run on boot.

***
![Logic analyzer error](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/Logic_analyzer_error.png)

  


 

  
