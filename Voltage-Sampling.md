<img src="https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/danger-diy-electricity.png" width="100"  />DANGER! THIS SECTION INVOLVES INTERACTING WITH HIGH VOLTAGE ELECTRICITY.  KNOW THE RISKS.  IF YOU ARE WORKING ON THIS HARDWARE, YOU ARE DOING SO AT YOUR OWN RISK.
***
The North American Power comes into homes using three wires, two hot (L0, L1) and neutral (N):![North American 120V x 2 Power source](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/240VAC_in_from_transformer.png)   
***
L0 and L1 are sampled after going through a voltage divider:  
![voltage divider](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/Voltage_sampling_voltage_divider.png) 
  ***  
The Voltage Sampling section of the schematic:  
![Voltage Sampling Kicad Schematic ](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/5810b760da41e85713d6877d5f1c9292ff73b8a7/images/Voltage_sampling_Kicad_design.png)

***

L0_SAMP and N connect to pins 16 and 15 of the first ATM90E26: 
![L0_SAMP_on_atm90e26](https://github.com/BitKnitting/HappyDay_ATM90e26_Kicad/blob/master/images/ATM90E26_diagram_for_L0_Samp.png)
***
The other ATM90E26 has a similar circuit design for L1_SAMP.