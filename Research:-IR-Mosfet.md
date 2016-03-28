
IR (MOSFET): 
Choice 1:
Part #: BSS138       Figure 2.1
Manufacturer: Fairchild Semiconductor
Cost: $0.21 from Mouser
Choice 2:
Part #: FQP30N06L       Figure 2.2
Manufacturer: Fairchild Semiconductor
Cost: $1.11 from Mouser



The pistol is required only to transmit infrared damage packets, not receive and read any. The process of transmitting IR is very simple. I must simply turn a IR LED on and off according to a specific protocol. To do this, I chose to use MOSFETs as a switch I can control from the MCU. I chose MOSFETs over BJTs because MOSFETs are voltage driven whereas BJTs are current driven and would require a carefully calculated current controlling resistor to get the current needed to flip the BJT. With the MOSFET, as long as the characteristic Gate Threshold Voltage is low enough, I can connect the gate directly to the MCU and just supply a high enough voltage while remaining within the capabilities of the board's supply. To accomplish that I needed to find “logic level” MOSFETs. 
Both choice 1 and choice 2 are logic level. With a digital output “1” @ 3.3V, I exceed the max threshold voltage of both BSS138 (1.5V) and FQP30N06L(2.5V). Other key factors were the breakdown voltages of the mosfets; 50V and 60V. Both are so large they will not be reached within normal operation of our application and therefore are safe. 
