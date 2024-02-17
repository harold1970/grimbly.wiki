# LD (Load) Command Documentation

## Overview

The ld command is used to load a value into a variable within the interpreter's custom scripting language. It allows assigning values to variables for later use in the script.

## Syntax

ld|type|variable|value

*  type: Specifies the data type of the value being loaded. Supported types include int (integer) and char (character).
*    variable: Specifies the name of the variable to which the value will be assigned.
*   value: Represents the value to be loaded into the variable. The format and interpretation of the value depend on its data type.

## Usage Examples

  Load Integer Value:

    ld|int|a|10

  This example loads the integer value 10 into the variable a.

Load Character Value:
      
      ld|char|a|hello world

Here, the character value 'hello world' is loaded into the variable a.

## Notes

*    Ensure that the type parameter matches the actual data type of the value being loaded.