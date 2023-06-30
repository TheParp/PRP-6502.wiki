The ALU can do multiple operations each accessible by its own pin : SUMS, AND, EOR, OR, and Shift Right.

The ALU inputs data from A & B registers and output in the Adder hold register (ADD).

It have 3 outputs for flags (Half-carry, Carry, Overflow) and 2 inputs for modes (Carry in, Decimal mode)

In my design, I will divide the ALU in 5 parts (1 for each possible operation).
Each part will always be active so I'm planing on using 74hct245 to switch between each operation.
SUMS

The first part to be designed will be the sums part since it is the main one and that it will control overflow, carry, half-carry, carry in and decimal mode.

Half-carry will always be active since it's only connected to the decimal adders and depends on decimal mode (DAA) being active to work. The carry output will alternate between a decimal carry or a binary carry depending on the mode.

I still don<t know if the overflow output depends on the decimal mode but for now, I will act as not (it<s only a Flag)