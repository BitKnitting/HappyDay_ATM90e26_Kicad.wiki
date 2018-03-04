<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/danger-diy-electricity.png" width="100"  />DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY. KNOW THE RISKS. IF YOU ARE WORKING ON THIS HARDWARE, YOU ARE DOING SO AT YOUR OWN RISK.
***

We used [Circuit Python](https://github.com/adafruit/circuitpython/releases) to test sending / receiving from the Feather to the atm90e26.  Install steps are given in the [Getting Readings page](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/wiki/Getting-Readings).
## Circuit Python files
The files to copy onto the Feather include:
* Test app - [simpletest.py](https://github.com/BitKnitting/HappyDay_ATM90e26_CircuitPython/blob/master/simpletest.py)  
* SPI device library - [spi_device.mpy](https://github.com/BitKnitting/HappyDay_ATM90e26_CircuitPython)
* ATM90E26 library - [HappyDay_atm90e26.mpy](https://github.com/BitKnitting/HappyDay_ATM90e26_CircuitPython)
  * Note we wrote up details on the ATM90E26 library on [this blog post](https://bitknitting.wordpress.com/2017/10/31/using-circuit-python-on-the-feather-huzzah/).
  
  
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

  


 

  
