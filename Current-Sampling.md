<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/danger-diy-electricity.png" width="100"  />DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY.  KNOW THE RISKS.  IF YOU ARE WORKING ON THIS HARDWARE, YOU ARE DOING SO AT YOUR OWN RISK.

***
Current sampling involves two [CTs](https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/introduction) connected to the Energy Monitor's current sampling circuit.
# Current Sampling Circuit
:![Kicad current sampling circuit](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/current_sampling_Kicad.png)  
From [p. 8 of the data sheet](http://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-46002-SE-M90E26-Datasheet.pdf):   
**I1P: Positive Input for L Line Current**  
**I1N: Negative Input for L Line Current**  
These pins are differential inputs for L line current. Input range is 5μVrms~25mVrms when gain is '24'
***
Two TRS 3.5mm audio jacks connect the CTs to the current sampling circuit:
![TRS Jack](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/TRS_connector.png)  
We are using the [SJ-3523-SMT-TR](http://www.cui.com/product/resource/sj-352x-smt-series.pdf) jack.
## Burden Resistor
We base our design off of [Tisham's work](https://github.com/whatnick?tab=repositories).  Tisham noted to us:  *I designed the 12Ω multiplier resistor to be at the limit of the 600mV RMS input limit of the ATM90E26.*   Looking at the [calculator for secondary peak-current on Learn/OpenEnergyMonitor](https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/interface-with-arduino), the maximum peak current coming from the CT should be 70mA.  This makes a peak-peak 141.4mA.  141.4mA * 12Ω = 1.7V peak-peak.  1.7Vpeak-peak =  .6Vrms ([here is the Vrms calculator we used](https://www.allaboutcircuits.com/tools/rms-voltage-calculator/)).  The calculation jives with the knowledge Tisham provided us.
## Samples
IP_0 & IN_0 measure the voltage differential across the 12Ω R for the L0 leg.  IP_1 & IN_1 measure the voltage differential across the 12Ω R for the L1 leg.  
  
After the burden resistor, the circuit continues through a [low pass filter](https://en.wikipedia.org/wiki/Low-pass_filter) where R = 100Ω and C = .33µF.  The cutoff frequency is: 1/2πRC = 1/(2*3.14*100*0.00000033) = ~ 4.83KHz.  The filter will block out signals that are at a frequency of roughly 5KHz and above.
## Connecting to the ATM90E26
IP and IN connect to pins 10 and 11:
![IP and IN connecting to pins 10 and 11 of the ATM90E26](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/current_sampling_pins_10_and_11_atm90e26_kicad.png)
# Current Transformers
For testing, we have been using the [SCT-013-000 YHDC Current Transformer](https://www.seeedstudio.com/Non-invasive-AC-Current-Sensor-%28100A-max%29-p-547.html). The challenge with using this CT is the small outer hole diameter (13mm).  The power wires coming into a house in North America have a hole diameter that is slightly bigger than 15mm (we measured our lines with a calliper):
![power wires coming into North American house](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/Power_wires_coming_into_house.png)   
  The power comes into a house through two hot wires ("legs" L0 and L1), and a neutral (N). 
# Test 
Our test setup included:
* The [YHDC SCT-013-000](https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/yhdc-ct-sensor-report).  We're using this one because it is common in DIY projects.  This particular CT has a current range of 0 to 100A.  (Most?) houses in NA can whip out up to 200A.  However, reading [comments on the Open Energy Monitor Forums](https://community.openenergymonitor.org/t/200-amp-current-sensors/3122) makes us think 100A max will be fine.  So for now, we'll continue using this CT.    
* A splitter that we discussed in a [blog post](https://bitknitting.wordpress.com/2017/10/07/trying-out-the-atm90e26-featherwing/).  The CT is snapped onto one of the power lines.
* A lamp plugged into the splitter: ![test lamp](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/test_lamp.jpg)
  
Here is an image of the scope reading we got when probing TP6 (I1P_0) and TP7 (I1N_0):
![Current scope test](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/scope_current_IP0_andIP1.png)