<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/danger-diy-electricity.png" width="100"  />DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY. KNOW THE RISKS. IF YOU ARE WORKING ON THIS HARDWARE, YOU ARE DOING SO AT YOUR OWN RISK.  
# Circuit Python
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



  


 

  
