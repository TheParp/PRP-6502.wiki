The B input register can access data from either the DB or the ADL. It is also able to invert the data from the DB.

3 inputs control the data in this register : DB/ADD (input data from DB), ADL/ADD (input data from ADL) and invDB/ADD (input inverted data from DB). 

Since the data output of this register is directly connected to the ALU, the output is always enabled by hardware.

I don't see any CLK input. I Will presume that CLK2 is the one to use on data.


![B_register](https://github.com/TheParp/PRP-6502/assets/138150195/29571081-01a4-479d-93fd-d432977db87e)

![Bregister](https://github.com/TheParp/PRP-6502/assets/138150195/d40d0579-f9b0-4ef8-aab1-de9f0ea30058)

