# MOV (move) command documentation

## Overview 
the mov command is used to transfer data between variables.

## Syntax
mov|variable 1|variable 2
* variable 1: variable to store transfer data 
* variable 2: variable to transfer data
## Usage examples
```
ld|int|a|10
ld|int|b|0
mov|b|a
```
this loads the value of 'a': 10 to 'b': 0, 'b' now equals 10
## Notes
* also works for chars

 