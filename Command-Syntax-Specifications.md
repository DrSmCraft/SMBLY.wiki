## SR
#### Name
Set Register

#### Syntax
* ```SR Register, Immediate``` Store the given immediate in the given register. This is the first of SR.
* ```SR Register, Register``` Copy the value of the second register into the first register. This is the second of SR.


#### Description
Store a value in a register. 

### Example
* ```SR $1, 10```
* ```SR $2, $1```

## ADD
#### Name
Addition

#### Syntax
* ```ADD Register, Immediate, Immediate```
* ```ADD Register, Immediate, Register```
* ```ADD Register, Register, Immediate``` 
* ```ADD Register, Register, Register``` 


#### Description
Add the values in register and store in the output register.

### Example
* ```ADD $1, 10, 20```
* ```ADD $2, 10, $1```
* ```ADD $2, $1, 10```
* ```ADD $3, $1, $2```
* ```ADD $3, $2, $2```


