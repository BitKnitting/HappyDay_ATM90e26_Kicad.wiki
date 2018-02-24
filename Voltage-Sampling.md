<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/danger-diy-electricity.png" width="100"  />DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY.  KNOW THE RISKS.  IF YOU ARE WORKING ON THIS HARDWARE, YOU ARE DOING SO AT YOUR OWN RISK.
***
The North American Power comes into homes using three wires, two hot (L0, L1) and neutral (N):![North American 120V x 2 Power source](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/240VAC_in_from_transformer.png)
***
L0 and L1 are sampled after going through a voltage divider:  
![voltage divider](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/Voltage_sampling_voltage_divider.png)

The simplest thing to test is the voltage sampling.  Here is the schematic design:

![Voltage Sampling Kicad Schematic ](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/5810b760da41e85713d6877d5f1c9292ff73b8a7/images/Voltage_sampling_Kicad_design.png)

***

Here is an image of the test setup:
![Image of Voltage Sampling test setup](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/Voltage_sampling_test_setup.png)

This part of the circuit is working.