## SR
#### Name
Set Register

#### Syntax
Destination register and an operand. The operand can be an immediate or another register.
* ```SR out-Register, operand-Immediate``` Store the given immediate operand in the out register.
* ```SR out-Register, operand-Register``` Copy the value of the operand register into the out register. 


#### Description
Store a value in a register. 

### Examples
* ```SR $1, 10```
* ```SR $2, $1```

---
## ADD
#### Name
Addition

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```ADD out-Register, operand-Immediate, operand-Immediate``` Add both immediate operands together and store them in the out register.
* ```ADD out-Register, operand-Immediate, operand-Register``` Add the immediate operand and the value in the register and store them in the out register.
* ```ADD out-Register, operand-Register, operand-Immediate``` Add the immediate operand and the value in the register and store them in the out register.
* ```ADD out-Register, operand-Register, operand-Register``` Add the values in the both register operands and store them in the out register.


#### Description
Add the operands and store in the output register.

### Examples
* ```ADD $1, 10, 20```
* ```ADD $2, 10, $1```
* ```ADD $2, $1, 10```
* ```ADD $3, $1, $2```
* ```ADD $3, $2, $2```


---
## SUB
#### Name
Subtract

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```SUB out-Register, operand-Immediate, operand-Immediate``` Subtract both immediate operands together and store them in the out register.
* ```SUB out-Register, operand-Immediate, operand-Register``` Subtract the immediate operand and the value in the register and store them in the out register.
* ```SUB out-Register, operand-Register, operand-Immediate``` Subtract the immediate operand and the value in the register and store them in the out register.
* ```SUB out-Register, operand-Register, operand-Register``` Subtract the values in the both register operands and store them in the out register.


#### Description
Subtract the operands and store in the output register. Since subtraction is not commutative, the order of operands matters. The second operand is subtracted from the first operand. For example, the equation ```$1 = 5 - 2``` is equivalent to ```SUB $1, 5, 2```.


### Examples
* ```SUB $1, 10, 20```
* ```SUB $2, 10, $1```
* ```SUB $2, $1, 10```
* ```SUB $3, $1, $2```
* ```SUB $3, $2, $2```


---
## MUL
#### Name
Multiplication

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```MUL out-Register, operand-Immediate, operand-Immediate``` Multiply both immediate operands together and store them in the out register.
* ```MUL out-Register, operand-Immediate, operand-Register``` Multiply the immediate operand and the value in the register and store them in the out register.
* ```MUL out-Register, operand-Register, operand-Immediate``` Multiply the immediate operand and the value in the register and store them in the out register.
* ```MUL out-Register, operand-Register, operand-Register``` Multiply the values in the both register operands and store them in the out register.


#### Description
Multiply the operands and store in the output register.

### Examples
* ```MUL $1, 10, 20```
* ```MUL $2, 10, $1```
* ```MUL $2, $1, 10```
* ```MUL $3, $1, $2```
* ```MUL $3, $2, $2```

---
## DIV
#### Name
Divide

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```DIV out-Register, operand-Immediate, operand-Immediate``` Divide both immediate operands together and store them in the out register.
* ```DIV out-Register, operand-Immediate, operand-Register``` Divide the immediate operand and the value in the register and store them in the out register.
* ```DIV out-Register, operand-Register, operand-Immediate``` Divide the immediate operand and the value in the register and store them in the out register.
* ```DIV out-Register, operand-Register, operand-Register``` Divide the values in the both register operands and store them in the out register.


#### Description
Divide the operands and store in the output register. Since division is not commutative, the order of operands matters. The second operand is divided into the first operand. For example, the equation ```$1 = 6 / 2``` is equivalent to ```DIV $1, 6, 2```.

### Exceptions
If the second operand is zero, then a divide by zero case is encountered. The execution of the program is halted and the exit code is 1.

### Examples
* ```DIV $1, 10, 20```
* ```DIV $2, 10, $1```
* ```DIV $2, $1, 10```
* ```DIV $3, $1, $2```
* ```DIV $3, $2, $2```


---
## MOD
#### Name
Modulo

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```MOD out-Register, operand-Immediate, operand-Immediate``` Modulo both immediate operands together and store them in the out register.
* ```MOD out-Register, operand-Immediate, operand-Register``` Modulo the immediate operand and the value in the register and store them in the out register.
* ```MOD out-Register, operand-Register, operand-Immediate``` Modulo the immediate operand and the value in the register and store them in the out register.
* ```MOD out-Register, operand-Register, operand-Register``` Modulo the values in the both register operands and store them in the out register.


#### Description
Modulo the operands and store in the output register. Since the modulo operation is derived from division, it is not commutative, the order of operands matters. The second operand is divided into the first operand and the remainder is stored in the output register. For example, the equation ```$1 = 5 % 2``` is equivalent to ```MOD $1, 5, 2```.

### Exceptions
If the second operand is zero, then a modulo by zero case is encountered. The execution of the program is halted and the exit code is 1.

### Examples
* ```MOD $1, 10, 20```
* ```MOD $2, 10, $1```
* ```MOD $2, $1, 10```
* ```MOD $3, $1, $2```
* ```MOD $3, $2, $2```



