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
- Used 16V 10,000µF capacitors for input and output filtering.
  
Added:

- IRLB3034 is Logic Level Gate: Can turn on properly at low gate drive voltage (around 3.7V–5V), which fits a 3.7V input setup without needing a complex high-voltage gate driver and very Low On-Resistance RDS(on). Keeps conduction losses and heat very low when handling high switching current peaks from the 33uH inductor.
- Use 33 µH Power Inductor to balanced energy transfer & ripple: At the fixed oscillator frequency set by the 4093N (22kΩ / 47nF), a 33 µH inductance provides a practical balance between fast magnetic charging during the MOSFET on-time and sufficient energy delivery per cycle to sustain a ~6V / 1A output without requiring an oversized core.
- 2SD882 NPN Transistor for gate drive stage, replacing BD135:
​Stronger gate drive & fast turn Off, the original BD135 was sufficient for driving a low-power piezo transformer, driving a high capacitance power MOSFET like the IRLB3034 requires higher peak current capability to charge and discharge the gate capacitance (Ciss) quickly. The D882 offers higher continuous/peak collector current ratings (up to 3A continuous / 7A peak), helping sharpen switching transitions and reduce linear region switching losses.  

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

The circuit was physically tested on perfboard, and the PCB layout was prepared for future fabrication. The target output of 16V has not yet been achieved under load. Further improvements are needed to improve output performance and stability.
