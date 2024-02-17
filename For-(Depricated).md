# For Command Documentation <ins>***DEPRECATED***</ins>
## Overview

The for command is used for creating loops within the script. It allows executing a block of code repeatedly as long as a specified condition evaluates to true.
## Syntax


*for|value of 'x' can be 'a' or 'b'|value of 'y' can be 'a' or 'b'|condition|if '/' -> target_instruction

*    condition: Specifies the condition to evaluate for each iteration of the loop.
*    target_instruction: Specifies the instruction to execute within the loop.

## Usage Example
```
print a 
for|a|10|+|0
```
This script creates a loop that continues to print the value of a as long as it is less than 10.

## Notes
*    Be cautious to avoid infinite loops by ensuring that the condition eventually evaluates to false, otherwise, the loop will continue indefinitely.