# If Command Documentation
## Overview

The if command is used for conditional branching within the script. It allows executing different code blocks based on the evaluation of a condition.
## Syntax

*if|variable|comparison_operator|variable|pc*

variable: Specifies the variable to be compared.
    
comparison_operator: Specifies the comparison operator (==, !=, <<, >>,<=,>=).

value: Represents the value to compare against.

pc: the line witch to jump to .

## Usage Example


`if|a|==|b|10|`

This command checks if the value of variable a is equal to b. If true, jumps to *pc* 10

## If exit
the same as *if* but if the statement is true then exit

## Notes

*    The if command allows implementing conditional logic within the script, enabling branching based on variable values or expressions.