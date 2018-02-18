<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/danger-diy-electricity.png" width="100"  />
DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY.  WE WILL NOT BE RESPONSIBLE FOR ANY DAMAGE OR LOSS.

***
We learned the circuit design for current measurements from [the Open Energy Monitor project](https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/interface-with-arduino):
![OEM Current Sampling Using Arduino Circuit](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/Arduino_AC_current_input_A.png)
OEM does a great job explaining the role of the CT (Current Transformer) and the burden resistor.  The role of the capacitor - C1 - gave us a moment  to review what we have learned about low pass filters based on our evolving knowledge about AC vs. DC voltage.  What C1 (obviously for most of you!) does is filter out the (much higher frequency) AC signal.  Now the DC signal - which is what we measure - can pass through. For more info on getting rid of DC noise, Google “high pass filter” or “DC blocking circuit."
***



Because of the atm90e26's expectation on current reading input, the circuit for the

Here is an image of the current sampling section in the Kicad schematic:
![Current Sampling section of Kicad schematic](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/version_B/images/current_sampling_Kicad.png)