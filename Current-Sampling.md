<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/danger-diy-electricity.png" width="100"  />DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY.  KNOW THE RISKS.  IF YOU ARE WORKING ON THIS HARDWARE, YOU ARE DOING SO AT YOUR OWN RISK.

***
Current sampling involves two [CTs](https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/introduction) connected to the Energy Monitor's current sampling circuit:![Kicad current sampling circuit](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/current_sampling_Kicad.png)
***
# Current Transformers
For testing, we have been using the [SCT-013-000 YHDC Current Transformer](https://www.seeedstudio.com/Non-invasive-AC-Current-Sensor-%28100A-max%29-p-547.html). The challenge with using this CT is the small hole diameter (13mm).  The power wires coming into a house in North America are much thicker:
![power wires coming into North American house](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/Power_wires_coming_into_house.png)   
  The power comes into our house on four wires: Two hot wires ("legs" L0 and L1), a neutral (N), and a ground. 
 
We learned the basics of circuit design for current measurements from [the Open Energy Monitor project](https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/interface-with-arduino):
![OEM Current Sampling Using Arduino Circuit](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/Arduino_AC_current_input_A.png)
OEM does a great job explaining the role of the CT (Current Transformer) and the burden resistor.  The role of the capacitor - C1 - gave us a moment  to review what we have learned about low pass filters based on our evolving knowledge about AC vs. DC voltage.  What C1 (obviously for most of you!) does is filter out the (much higher frequency) AC signal.  Now the DC signal - which is what we measure - can pass through. For more info on getting rid of DC noise, Google “high pass filter” or “DC blocking circuit."
***
We're using the atm90e26 to read in current samples.  Pins 10 and 11 of the atm90e26 (the current reading inputs for I1P and I1N) are **differential inputs**. The current samples are not assumed to be pre-processed through a voltage divider, as is the case if we were using an Arduino. 

Here is an image of the current sampling section in the Kicad schematic:
![Current Sampling section of Kicad schematic](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/current_sampling_Kicad.png)
***
[Tisham](https://github.com/whatnick?tab=repositories) noted to us:  *I designed the 12ohm multiplier resistor to be at the limit of the 600mV RMS input limit of the ATM90E26.*   
  
The CT plugs into a TRS 3.5mm audio jack
![TRS 3.5mm audio jack](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/TRS_connector.png)

***

Our test setup included:
* The [YHDC SCT-013-000](https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/yhdc-ct-sensor-report).  We're using this one because it is common in DIY projects.  This particular CT has a current range of 0 to 100A.  (Most?) houses in NA can whip out up to 200A.  However, reading [comments on the Open Energy Monitor Forums](https://community.openenergymonitor.org/t/200-amp-current-sensors/3122) makes us think 100A max will be fine.  So for now, we'll continue using this CT.    
* A splitter that we discussed in a [blog post](https://bitknitting.wordpress.com/2017/10/07/trying-out-the-atm90e26-featherwing/).  The CT is snapped onto one of the power lines.
* A lamp plugged into the splitter: ![test lamp](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/test_lamp.jpg)
  
Here is an image of the scope reading we got when probing TP6 (I1P_0) and TP7 (I1N_0):
![Current scope test](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/scope_current_IP0_andIP1.png)