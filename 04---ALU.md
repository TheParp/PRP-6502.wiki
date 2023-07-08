The ALU (CD) can do multiple operations each accessible by its own pin : SUMS, ANDS, EORS, ORS, and Shift Right (SRS).

The ALU inputs data from A & B registers and output in the Adder hold register (ADD).

It have 3 outputs for flags (Half-carry [HC], Carry [ACR], Overflow [AVR]) and 2 inputs for modes (Carry in [I/ADDC], Decimal mode [DAA})

In my design, I will divide the ALU in 5 parts (1 for each possible operation).
Each part will always be active so I'm planing on using 74hct245 to switch between each operation.

## SUMS

The first part to be designed will be the sums part since it is the main one and that it will control overflow, carry, half-carry, carry in and will have to act differently depending if its in decimal mode or not.

Half-carry will always be active since it's only connected to the decimal adders and depends on decimal mode (DAA) being active to work. 

The carry output will alternate between a decimal carry or a binary carry depending on the mode. More about that, it will also be activated when the ALU uses operation SRS (shift right)

I still don't know if the overflow output depends on the decimal mode but for now, I will act as not (it<s only a Flag)

![222](https://github.com/TheParp/PRP-6502/assets/138150195/dbf27ada-19cd-4e56-9d07-dfc206f64f22)


## ANDS, EORS, ORS

These part are very simple. Only gates will drive those operations.

![111](https://github.com/TheParp/PRP-6502/assets/138150195/35e3f109-b812-4cb4-9a0c-3892d7dc7bb7)

![222](https://github.com/TheParp/PRP-6502/assets/138150195/a40666bd-314b-423c-8386-426f539086c2)

![333](https://github.com/TheParp/PRP-6502/assets/138150195/4ec18ee2-b17d-4366-8f06-df70b1b76ca8)


## SRS (shift Right)

The SRS shift right the bits from A input register and carry the Lower bit. Carry In from Instructions replace the higher bit. That means that I have to design a switching circuit to send the carry from SUMS or from SRS to the Flag register.

![111](https://github.com/TheParp/PRP-6502/assets/138150195/0dd01531-e266-45f0-bd1b-8c6ac2b32b1d)

I recently found this video, explaining what happens to the carry in the case of a shift right. Apparently, there would be a register missing in the original version That is anable, hardware like, to make the rotate operation. I should be able to add a ROR operation on harware

## ADD (Adder Hold Register)

This part of the ALU control the output of the ALU. It will store the result of the operation and present it to the selected bus (SB or ADL). There are 3 controls for this register : ADD/ADL, ADD/SB(0-6) and ADD/SB(7). Meaning that the ADD can sent bit 0-6 AND/OR 7 on the SB output bus.

![111](https://github.com/TheParp/PRP-6502/assets/138150195/a7e983e4-a0aa-4136-b5df-d1c412dac107)

![222](https://github.com/TheParp/PRP-6502/assets/138150195/e3cbcb56-a936-4e45-907d-72d0db884dab)

