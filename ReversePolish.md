# Reverse Polish Notation
## AKA postfix notation

Reverse Polish notation is a way to write arithmetic expressions such that operators follow their operand(s). Unlike typical infix notation, where a binary operator comes in between its two operands, postfix notation eliminates the need for parentheses.

e.g.: Even though the operands and operations are in the same order for the following two infix expressions, the results differ depending on the placement of parentheses:
* a + b * c 
* (a + b) * c

The above two expressions would be written as follows in postfix notation:
* a b c * +
* a b + c *
