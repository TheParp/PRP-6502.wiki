As I understand it, the Decimal Adjuster Adder converts the result of a decimal operation so that the two half-bytes stay in BCD (Binary Coded Decimal). If the ALU performs a Decimal SUMS it will add 6 to the half-byte greater than 9.
To perform this task, SB is divided in two half-bytes
I have not yet discovered what DSA is for but it is controlled by the logic control. It would add 10 to the two half-bytes coming from SB.

The logic gates to control the adder is on the big diagram so I will design it that way. Its output will always be available to the Accumulator(AC) via wires.


![Sans titre](https://github.com/TheParp/PRP-6502/assets/138150195/7aba1347-4b76-44f2-91f1-778f7bb57b35)
