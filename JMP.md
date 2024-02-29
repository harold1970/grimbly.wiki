# JMP (jump) documentation
## Overview
the JMP command is used like the if command, the syntax is better and it has more capabilities
if it is true jump to the location else skip over the line
## Syntax
`jmp|*variable*|*modifier*|*second variable*|*jmp to*`
* Variable/second variable: the variables you want to compare **a** or **b**
* Modifier: *=*,*<*,*>*,*!*, *<=* and *>=*
* jmp to: the line in your script where you want to jump
## Usage Example
```
/| loads a = 10 and b = 5
ld|int|a|10
ld|int|b|5
/| jump to line 7 if a != b
jmp|a|!|b|7
/| jump to line 0 if a == a
jmp|a|==|a|0
print|hello world
```
this script loads the value 10 into a and 5 into b
then if a != b go to line 7 (print|hello world)
if a == b go to line 0 (/| loads a = 10 and b = 5)