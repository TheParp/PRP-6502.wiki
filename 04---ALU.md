The ALU (CD) can do multiple operations each accessible by its own pin : SUMS, ANDS, EORS, ORS, and Shift Right (SRS).

The ALU inputs data from A & B registers and output in the Adder hold register (ADD).

It have 3 outputs for flags (Half-carry [HC], Carry [ACR], Overflow [AVR]) and 2 inputs for modes (Carry in [I/ADDC], Decimal mode [DAA})

In my design, I will divide the ALU in 5 parts (1 for each possible operation).
Each part will always be active so I'm planing on using 74hct245 to switch between each operation.

## SUMS

The first part to be designed will be the sums part since it is the main one and that it will control overflow, carry, half-carry, carry in and will have to act differently depending if its in decimal mode or not.

Half-carry will always be active since it's only connected to the decimal adders and depends on decimal mode (DAA) being active to work. 

The carry output will alternate between a decimal carry or a binary carry depending on the mode. More about that, it will also be activated when the ALU uses operation SRS (shift right)

The overflow Flag output should change depending on using or not the decimal mode




## ANDS, EORS, ORS

These part are very simple. Only gates will drive those operations.




## SRS (shift Right)

The SRS shift right the bits from A input register and carry the Lower bit. Carry In from Instructions replace the higher bit. That means that I have to design a switching circuit to send the carry from SUMS or from SRS to the Flag register.



I recently found this video, explaining what happens to the carry in the case of a shift right. Apparently, there would be a register missing in the original version That is anable, hardware like, to make the rotate operation. I should be able to add a ROR operation on harware

## ADD (Adder Hold Register)

This part of the ALU control the output of the ALU. It will store the result of the operation and present it to the selected bus (SB or ADL). There are 3 controls for this register : ADD/ADL, ADD/SB(0-6) and ADD/SB(7). Meaning that the ADD can sent bit 0-6 AND/OR 7 on the SB output bus.



