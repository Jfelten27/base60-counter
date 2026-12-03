# Circuit Project 3: Base 60 Up/Down Counter
- CSCE211 Digital Logic Design
- Group Members: Jose Felten, Katie Kilborn, Wyatt Bowen
- Completed: Implementation of System, Debugging of System, Creation of Documentation for System

## Description: 
For this project we implemented a base 60 up-down counter in Logisim using T flip-flops and logic gates. We used to seven segment displays to display values from 00 to 59. There are two counters we used to create this because we needed to increase the tens and ones digits separately. The first counter is a base 10 counter, and it controls the ones digits counting from 0 to 9. The second counter is a base-10 counter, and it controls the tens digits counting from 0 to 5. Together, the system is able to count from 00 to 59. There is also a binary input pin used to direct the counter to either count up or down depending on its value. When it is equal to 0, it counts from 00 to 59 and loops back to 00. When it is equal to 1, it counts down from 59 to 00 and loops back to 59.

## What Was Used?
- T-Flip Flops: Store current binary values of counter and values get changed based on logic and triggers from the clock
- Logic gates: We used AND, OR, NOT, and NOR gates to create the logic of the circuit. They are used to determine when the T flip-flop toggles. 
- Binary Input Pin: Controls direction of the counter
- Clock: Advances the values of the counter
- Seven-Segment Displays: Two of these to display both the base six counter value and the base 10 counter value
- Decoder: Converts binary counter values into signals that display the number for each display.
