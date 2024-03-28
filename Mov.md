# MOV (move) command documentation

## overview 
the mov command is used to transfer data between variables.

## syntax
mov|variable 1|variable 2
* variable 1: variable to store transfer data 
* variable 2: variable to transfer data
## usage examples
```
ld|int|a|10
ld|int|b|0
mov|b|a
```
this loads the value of 'a': 10 to 'b': 0, 'b' now equals 10
## notes
* also works for chars

 