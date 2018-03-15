<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/danger-diy-electricity.png" width="100"  />DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY. KNOW THE RISKS. IF YOU ARE WORKING ON THIS HARDWARE, YOU ARE DOING SO AT YOUR OWN RISK. 
***
# Installation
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
* copy over the libs to talk to the ATM90E26 over SPI.  The files can be found at [this GitHub site](https://github.com/BitKnitting/HappyDay_ATM90e26_CircuitPython)
```
cp -X spi_device.mpy /Volumes/CIRCUITPY/lib  
cp -X HappyDay_ATM90e26.mpy /Volumes/CIRCUITPY/lib  
cp -X simpletest.py /Volumes/CIRCUITPY/main.py
```
**NOTE: copied simpletest to main so that the script will run when the Feather is rebooted.**  
  
**NOTE: [This blog post](https://bitknitting.wordpress.com/2017/10/31/using-circuit-python-on-the-feather-huzzah/) details our ATM90E26 Circuit Python library.   
# Try It Out
* Find out what port the Feather is on: `$ ls /dev/tty.usb*`
For example, ours returned `/dev/tty.usbmodem14231`
* Start a screen session: `screen /dev/tty.usbmodem14231 baudrate:15200`
* hit Return as much as needed to get to the REPL prompt (>>>)
If you see the REPL prompt, all is well.
   



  


 

  
