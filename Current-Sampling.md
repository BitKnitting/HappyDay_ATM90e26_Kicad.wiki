<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/danger-diy-electricity.png" width="100"  />
DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY.  WE WILL NOT BE RESPONSIBLE FOR ANY DAMAGE OR LOSS.

***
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

Here is an image of the scope reading we got when probing TP6 (I1P_0) and TP7 (I1N_0):
![Current scope test](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/scope_current_IP0_andIP1.png)