3.7V to 16V DC-DC Boost Converter

Circuit Modification, Perfboard Testing & PCB Design

Project Overview

- Modified an existing reference circuit to build an open loop DC to DC boost converter.
- The design target was to increase the input voltage from 3.7V to 16V.
- The circuit was tested on perfboard using different loads.
- The output reached approximately 16V without a load, but dropped to around 6V with a CREE XHP70 LED and around 3V with a 12V light bulb.
- A PCB layout was also prepared for future fabrication.

Circuit Modifications

- Reconfigured the oscillator section using a 4093N Schmitt-trigger NAND IC.
- Replaced the variable potentiometer with fixed 22kΩ and 47nF timing components.
- Replaced the original transformer-based output stage with an inductor-based boost stage.
- Added a 33µH inductor, D882 transistor, IRLB3034 MOSFET, and HBR2045 rectifier diode.
- Used 16V 10,000µF capacitors for input and output filtering.
- Selected fixed component values for easier assembly.

Perfboard Testing & Results

- Tested the circuit physically on perfboard.
- Achieved approximately 16V under no load conditions.
- The output dropped to approximately 6V when connected to a CREE XHP70 LED.
- When tested with a 12V light bulb, the output dropped further to approximately 3V.
- The test results showed that the output voltage was strongly affected by the connected load.

Thermal Behavior

- The HBR2045 rectifier diode became hot during operation with the CREE XHP70 LED.
- The D882 transistor and IRLB3034 MOSFET remained relatively cool during testing.
- A heatsink was selected as a solution to help reduce heat from the HBR2045 diode.
- The diode did not show the same heating issue during the 12V light bulb test.

PCB Design & Next Steps

- Designed wider and shorter traces for high-current paths to help reduce voltage drop and unwanted inductance.
- Separated the CD4093N control section from the power switching section to reduce possible electrical noise.
- Planned additional copper area around the HBR2045 diode for better heat dissipation.
- Planned further checks on the D882 driver and MOSFET gate connections.
- Future work includes PCB fabrication, temperature measurements, and further testing with different loads.

Project Status

The circuit was physically tested on perfboard, and the PCB layout was prepared for future fabrication. The target output of 16V has not yet been achieved under load. Further improvements are needed to improve output performance and stability.
