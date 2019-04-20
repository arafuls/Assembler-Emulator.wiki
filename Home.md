Welcome to the Assembler-Emulator wiki!

The code within this repository mimics a decimal computer with only 10,000 words worth of memory, where each word consisting of 6 digits.

The machine language for this computer is structured as:
[    2 digits    |    4 digits     ]
[ operation code | address portion ]

**OPERATION CODE AND MEANINGS**
* ADD 01 ACC <-- c(ACC) + c(ADDR) 
* SUBTRACT 02 ACC <-- c(ACC) - c(ADDR) 
* MULTIPLY 03 ACC <-- c(ACC) * c(ADDR) 
* DIVIDE 04 ACC <-- c(ACC) / c(ADDR) 
* LOAD 05 ACC <-- c(ADDR) 
* STORE 06 ADDR <-- c(ACC) 
* READ 07 A line is read and its first 6 digits are placed in the specified address. 
* WRITE 08 c(ADDR) is displayed 
* BRANCH 09 go to ADDR for next instruction
* BRANCH MINUS 10 go to ADDR if c(ACC) < 0
* BRANCH ZERO 11 go to ADDR if c(ACC) = 0
* BRANCH POSITIVE 12 go to ADDR if c(ACC) > 0
* HALT 13 terminate execution