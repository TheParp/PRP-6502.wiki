As I understand it, the Decimal Adjuster Adder converts the result of a decimal operation so that the two half-bytes stay in BCD (Binary Coded Decimal). If the ALU performs a Decimal SUMS it will add 6 to the half-byte greater than 9.
To perform this task, SB is divided in two half-bytes
DSA would be the control for decimal substractions. It would add 10 to the two half-bytes coming from SB.

I found this thread on 6502.org http://forum.6502.org/viewtopic.php?f=8&t=2208&start=135 that try to explain the timing and the activation sequence of the BCD mode but by this info (10 years ago), DSA would add 6 to the result and that is contrary to what is shown in the main diagram. This too http://www.6502.org/tutorials/decimal_mode.html

Here a document that explains Subs and Adds in chapter 5 http://retro.hansotten.nl/uploads/books/Programming_and_Interfacing_6502_with_Experiments.pdf

Maybe all the software is supposed to work with normally high?

The logic gates to control the adder is on the big diagram so I will design it that way. Its output will always be available to the Accumulator(AC) via wires.


![Sans titre](https://github.com/TheParp/PRP-6502/assets/138150195/7aba1347-4b76-44f2-91f1-778f7bb57b35)
