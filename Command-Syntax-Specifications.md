# Command Syntax Specifications

Essential and Mathematical operations
---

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



---
## EQ
#### Name
Equality

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```EQ out-Register, operand-Immediate, operand-Immediate``` Compare both immediate operands together and store the result in the out register.
* ```EQ out-Register, operand-Immediate, operand-Register``` Compare the immediate operand and the value in the register and store the result in the out register.
* ```EQ out-Register, operand-Register, operand-Immediate``` Compare the immediate operand and the value in the register and store the result in the out register.
* ```EQ out-Register, operand-Register, operand-Register``` Compare the values in the both register operands and store the result in the out register.


#### Description
Compare both operands to each other. If they are equal, then store a one in the output register. Otherwise, store a zero in the output register.

### Examples
* ```EQ $1, 10, 20```
* ```EQ $2, 10, $1```
* ```EQ $2, $1, 10```
* ```EQ $3, $1, $2```
* ```EQ $3, $2, $2```



---
## NEQ
#### Name
No Equality

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```NEQ out-Register, operand-Immediate, operand-Immediate``` Compare both immediate operands together and store the result in the out register.
* ```NEQ out-Register, operand-Immediate, operand-Register``` Compare the immediate operand and the value in the register and store the result in the out register.
* ```NEQ out-Register, operand-Register, operand-Immediate``` Compare the immediate operand and the value in the register and store the result in the out register.
* ```NEQ out-Register, operand-Register, operand-Register``` Compare the values in the both register operands and store the result in the out register.


#### Description
Compare both operands to each other. If they are not equal, then store a one in the output register. Otherwise, store a zero in the output register.

### Examples
* ```NEQ $1, 10, 20```
* ```NEQ $2, 10, $1```
* ```NEQ $2, $1, 10```
* ```NEQ $3, $1, $2```
* ```NEQ $3, $2, $2```


---
## GT
#### Name
Greater Than

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```GT out-Register, operand-Immediate, operand-Immediate``` Compare both immediate operands together and store the result in the out register.
* ```GT out-Register, operand-Immediate, operand-Register``` Compare the immediate operand and the value in the register and store the result in the out register.
* ```GT out-Register, operand-Register, operand-Immediate``` Compare the immediate operand and the value in the register and store the result in the out register.
* ```GT out-Register, operand-Register, operand-Register``` Compare the values in the both register operands and store the result in the out register.


#### Description
Compare both operands to each other. If the first operand is greater than the second, store a one in the output register. Otherwise, store a zero in the output register.

### Examples
* ```GT $1, 10, 20```
* ```GT $2, 10, $1```
* ```GT $2, $1, 10```
* ```GT $3, $1, $2```
* ```GT $3, $2, $2```


---
## GTE
#### Name
Greater Than or Equal

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```GTE out-Register, operand-Immediate, operand-Immediate``` Compare both immediate operands together and store the result in the out register.
* ```GTE out-Register, operand-Immediate, operand-Register``` Compare the immediate operand and the value in the register and store the result in the out register.
* ```GTE out-Register, operand-Register, operand-Immediate``` Compare the immediate operand and the value in the register and store the result in the out register.
* ```GTE out-Register, operand-Register, operand-Register``` Compare the values in the both register operands and store the result in the out register.


#### Description
Compare both operands to each other. If the first operand is greater or equal to the second, store a one in the output register. Otherwise, store a zero in the output register.

### Examples
* ```GTE $1, 10, 20```
* ```GTE $2, 10, $1```
* ```GTE $2, $1, 10```
* ```GTE $3, $1, $2```
* ```GTE $3, $2, $2```


---
## LT
#### Name
Less Than

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```LT out-Register, operand-Immediate, operand-Immediate``` Compare both immediate operands together and store the result in the out register.
* ```LT out-Register, operand-Immediate, operand-Register``` Compare the immediate operand and the value in the register and store the result in the out register.
* ```LT out-Register, operand-Register, operand-Immediate``` Compare the immediate operand and the value in the register and store the result in the out register.
* ```LT out-Register, operand-Register, operand-Register``` Compare the values in the both register operands and store the result in the out register.


#### Description
Compare both operands to each other. If the first operand is less than the second, store a one in the output register. Otherwise, store a zero in the output register.

### Examples
* ```LT $1, 10, 20```
* ```LT $2, 10, $1```
* ```LT $2, $1, 10```
* ```LT $3, $1, $2```
* ```LT $3, $2, $2```


---
## LTE
#### Name
Less Than or Equal

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```LTE out-Register, operand-Immediate, operand-Immediate``` Compare both immediate operands together and store the result in the out register.
* ```LTE out-Register, operand-Immediate, operand-Register``` Compare the immediate operand and the value in the register and store the result in the out register.
* ```LTE out-Register, operand-Register, operand-Immediate``` Compare the immediate operand and the value in the register and store the result in the out register.
* ```LTE out-Register, operand-Register, operand-Register``` Compare the values in the both register operands and store the result in the out register.


#### Description
Compare both operands to each other. If the first operand is less than or equal to the second, store a one in the output register. Otherwise, store a zero in the output register.

### Examples
* ```LTE $1, 10, 20```
* ```LTE $2, 10, $1```
* ```LTE $2, $1, 10```
* ```LTE $3, $1, $2```
* ```LTE $3, $2, $2```


---
## AND
#### Name
Bitwise And

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```AND out-Register, operand-Immediate, operand-Immediate``` Calculate bitwise and from the immediate operands together and store the result in the out register.
* ```AND out-Register, operand-Immediate, operand-Register``` Calculate bitwise and from the immediate operand and the value in the register and store the result in the out register.
* ```AND out-Register, operand-Register, operand-Immediate``` Calculate bitwise and from the immediate operand and the value in the register and store the result in the out register.
* ```AND out-Register, operand-Register, operand-Register``` Calculate bitwise and from the values in the both register operands and store the result in the out register.


#### Description
Calculate bitwise and given two operands and store the result in the out register.

### Examples
* ```AND $1, 10, 20```
* ```AND $2, 10, $1```
* ```AND $2, $1, 10```
* ```AND $3, $1, $2```
* ```AND $3, $2, $2```


---
## OR
#### Name
Bitwise Or

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```OR out-Register, operand-Immediate, operand-Immediate``` Calculate bitwise or from the immediate operands together and store the result in the out register.
* ```OR out-Register, operand-Immediate, operand-Register``` Calculate bitwise or from the immediate operand and the value in the register and store the result in the out register.
* ```OR out-Register, operand-Register, operand-Immediate``` Calculate bitwise or from the immediate operand and the value in the register and store the result in the out register.
* ```OR out-Register, operand-Register, operand-Register``` Calculate bitwise or from the values in the both register operands and store the result in the out register.


#### Description
Calculate bitwise or given two operands and store the result in the out register.

### Examples
* ```OR $1, 10, 20```
* ```OR $2, 10, $1```
* ```OR $2, $1, 10```
* ```OR $3, $1, $2```
* ```OR $3, $2, $2```


---
## NOT
#### Name
Bitwise Not

#### Syntax
Destination register and a single operand. The operand can be an immediate or a register.

* ```NOT out-Register, operand-Immediate``` Calculate bitwise not from the immediate operand and store the result in the out register.
* ```NOT out-Register, operand-Register``` Calculate bitwise not from the immediate operand and store the result in the out register.


#### Description
Calculate bitwise not from the given operand and store the result in the out register.

### Examples
* ```NOT $1, 10```
* ```NOT $2, $1```



---
## XOR
#### Name
Bitwise Exclusive Or

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```XOR out-Register, operand-Immediate, operand-Immediate``` Calculate bitwise or from the immediate operands together and store the result in the out register.
* ```XOR out-Register, operand-Immediate, operand-Register``` Calculate bitwise or from the immediate operand and the value in the register and store the result in the out register.
* ```XOR out-Register, operand-Register, operand-Immediate``` Calculate bitwise or from the immediate operand and the value in the register and store the result in the out register.
* ```XOR out-Register, operand-Register, operand-Register``` Calculate bitwise exclusive or from the values in the both register operands and store the result in the out register.


#### Description
Calculate bitwise exclusive or given two operands and store the result in the out register.

### Examples
* ```XOR $1, 10, 20```
* ```XOR $2, 10, $1```
* ```XOR $2, $1, 10```
* ```XOR $3, $1, $2```
* ```XOR $3, $2, $2```



---
## SLL
#### Name
Arithmetic Left bit-shift

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```SLL out-Register, operand-Immediate, operand-Immediate``` Shift the bits of the first immediate operand to the left, by the second immediate operand amount arithmetically, and store the result in the out register.
* ```SLL out-Register, operand-Immediate, operand-Register``` Shift the bits of the first immediate operand to the left, by the second register operand amount arithmetically, and store the result in the out register.
* ```SLL out-Register, operand-Register, operand-Immediate``` Shift the bits of the first register operand to the left, by the second immediate operand amount arithmetically, and store the result in the out register.
* ```SLL out-Register, operand-Register, operand-Register``` Shift the bits of the first register operand to the left, by the second register operand amount arithmetically, and store the result in the out register.


#### Description
Shift the bits of the first operand to the left, by the second operand amount arithmetically, and store the result in the out register.

### Examples
* ```SLL $1, 10, 20```
* ```SLL $2, 10, $1```
* ```SLL $2, $1, 10```
* ```SLL $3, $1, $2```
* ```SLL $3, $2, $2```



---
## SRL
#### Name
Arithmetic Right bit-shift

#### Syntax
Destination register and two operands. The operands can be immediates or other registers.

* ```SRL out-Register, operand-Immediate, operand-Immediate``` Shift the bits of the first immediate operand to the right, by the second immediate operand amount arithmetically, and store the result in the out register.
* ```SRL out-Register, operand-Immediate, operand-Register``` Shift the bits of the first immediate operand to the right, by the second register operand amount arithmetically, and store the result in the out register.
* ```SRL out-Register, operand-Register, operand-Immediate``` Shift the bits of the first register operand to the right, by the second immediate operand amount arithmetically, and store the result in the out register.
* ```SRL out-Register, operand-Register, operand-Register``` Shift the bits of the first register operand to the right, by the second register operand amount arithmetically, and store the result in the out register.


#### Description
Shift the bits of the first operand to the right, by the second operand amount arithmetically, and store the result in the out register.

### Examples
* ```SRL $1, 10, 20```
* ```SRL $2, 10, $1```
* ```SRL $2, $1, 10```
* ```SRL $3, $1, $2```
* ```SRL $3, $2, $2```




System operations
---
## LBL
#### Name
Label

#### Syntax
The name of the label

* ```LBL name-Label``` Create a label with a specific name.


#### Description
Create a label with a specific name in the code. The name of the label must be a colon ( : ) followed by a sequence of alphanumeric characters. Whitespaces, punctuation and other non-alphanumeric characters are not allowed. ALl label names must be unique. A label that has the same name as another is not allowed. [Learn more](https://github.com/DrSmCraft/SMBLY/wiki/Labels).

### Examples
* ```LBL :loop```
* ```LBL :start```
* ```LBL :UserInput```

---
## JUMP
#### Name
Jump
#### Syntax
The name of the label to jump to.

* ```JUMP name-Label``` Jump to the point where the label operand is.


#### Description
Jump to a point in the code where the label with a specific name has been created.

### Examples
* ```JUMP :loop```
* ```JUMP :start```
* ```JUMP :UserInput```


---
## JEQ
#### Name
Jump on Equality
#### Syntax
First register operand, second register/immediate operand and a label. (**NOTE:** The first operand must be a register)

* ```JEQ operand-Register, operand-Register, name-Label ``` Jump to the point where the label operand is if the two register operands are equal. Otherwise, continue to the next line.
* ```JEQ operand-Register, operand-Immediate, name-Label``` Jump to the point where the label operand is if the register operand and immediate operand are equal. Otherwise, continue to the next line.

#### Description
Jump to the point where the label operand is if the two operands are equal. Otherwise, continue to the next line.

### Examples
* ```JEQ $1, 1, :loop```
* ```JEQ $1, $5,:start```


---
## JNQ
#### Name
Jump on No Equality
#### Syntax
First register operand, second register/immediate operand and a label. (**NOTE:** The first operand must be a register)

* ```JNQ operand-Register, operand-Register, name-Label ``` Jump to the point where the label operand is if the two register operands are not equal. Otherwise, continue to the next line.
* ```JNQ operand-Register, operand-Immediate, name-Label``` Jump to the point where the label operand is if the register operand and immediate operand are not equal. Otherwise, continue to the next line.

#### Description
Jump to the point where the label operand is if the two operands are not equal. Otherwise, continue to the next line.

### Examples
* ```JNQ $1, 1, :loop```
* ```JNQ $1, $5,:start```


---
## PRINT
#### Name
Print
#### Syntax
A single  operand. It could be a register or a directive.

* ```PRINT operand-Register``` Print the value in the register operand.
* ```PRINT operand-Directive``` Print the value of a declared directive.

#### Description
Print the value of the given operand without a newline at the end. If a newline is desired, use [PRINTLN](https://github.com/DrSmCraft/SMBLY/wiki/Command-Syntax-Specifications#println).
### Examples
* ```PRINT $1```
* ```PRINT .greeting```


---
## PRINTLN
#### Name
Print with new line

#### Syntax
A single  operand. It could be a register or a directive.

* ```PRINT operand-Register``` Print the value in the register operand.
* ```PRINT operand-Directive``` Print the value of a declared directive.

#### Description
Print the value of the given operand with a newline at the end. If a newline is not desired, use [PRINT](https://github.com/DrSmCraft/SMBLY/wiki/Command-Syntax-Specifications#print).
### Examples
* ```PRINT $1```
* ```PRINT .greeting```


---
## HALT
#### Name
Halt

#### Syntax
No operands needed.

* ```HALT``` Stop the program execution.

#### Description
Stop the program execution.

### Examples
* ```HALT```


---
## INPUT
#### Name
Input

#### Syntax
Destination register.

* ```INPUT out-Register``` Wait for user to enter an integer and store it in the out register.

#### Description
Wait for user to enter an integer and store it in the out register.

### Examples
* ```INPUT $1```
* ```INPUT $3```


---
## Declare
#### Name
Declare 

#### Syntax
Destination register.

* ```DECLARE name-Directive, value-String``` Create a directive with the specified name and a string value.

#### Description
Declare a new directive with a name and a value. The name must be a period ( . ) followed by a sequence of alphanumeric characters. The value is a string literal. Any character is allowed within the double quotes ( " ) except for double quotes. [Learn more](https://github.com/DrSmCraft/SMBLY/wiki/Directives).

### Examples
* ```DECLARE .greeting, "Hello, World!"```
* ```DECLARE .exitMessage, "The program is stopping."```
