# Registers

## Introduction
Registers are memory units that store integer values. A register can store an 32-bit signed integer. By default, there are 100 registers in the SMBLY architecture. Registers are denoted with a $ followed by a positive integer index of the register. For example ```$1``` is register one and ```$23``` is register 23.

## Utilization

Registers can be written to or read from with the proper commands.

### Writing to registers
The command ```SR``` will write a value to a register.

I.e. ```SR $1, 15``` will write fifteen into register one.

There are other commands that can also write to registers, such as ADD, SUB, MUL, DIV, etc.


### Reading from registers

Other commands, such as, ```PRINT``` will read from registers. 

I.e. ```PRINT $1``` will read the value stored in register one and print it to the terminal.
