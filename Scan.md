# Scan Command Documentation
## Overview

The scan command is used to prompt the user for input during script execution. It allows interaction with the user by capturing input from the standard input stream.
## Syntax

*scan|type|variable|prompt_message*

type:char or int

variable: the variable you want to store the user input in

prompt_message: Specifies the message to display as a prompt to the user.

## Usage Example


`scan|char|name|Enter your name:` 

This command prompts the user to enter their name with the message "Enter your name: ".
## Notes

   * The scan command waits for the user to input a value from the standard input stream before proceeding with script execution.
   * The input value is typically stored in a variable for later use within the script.