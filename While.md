# While Command Documentation
## Overview

The while command is used for creating loops within the script. It allows executing a block of code repeatedly as long as a specified condition evaluates to true.
## Syntax


*while|value of 'x' can be 'a' or 'b'|value of 'y' can be 'a' or 'b'|condition|if '/' -> target_instruction

*    condition: Specifies the condition to evaluate for each iteration of the loop.
*    target_instruction: Specifies the instruction to execute within the loop.

## Usage Example
```
print a 
while|a|10|+|0
```
This script creates a loop that continues to print the value of a as long as it is less than 10.

## Notes

*    The while command allows implementing iterative logic within the script, enabling repeated execution of a block of code based on a specified condition.
*    It's important to ensure that the condition provided evaluates to a boolean value (true or false) to control the loop correctly.
*    Be cautious to avoid infinite loops by ensuring that the condition eventually evaluates to false, otherwise, the loop will continue indefinitely.