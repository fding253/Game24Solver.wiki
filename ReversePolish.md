# Reverse Polish Notation (AKA postfix notation)

Reverse Polish notation is a way to write arithmetic expressions such that operators follow their operand(s). Unlike typical infix notation, where a binary operator comes in between its two operands, postfix notation eliminates the need for parentheses.

e.g.: Even though the operands and operations are in the same order for the following two infix expressions, the results differ depending on the placement of parentheses:
* a + b * c 
* (a + b) * c

The above two expressions could be written as follows in postfix notation:
* a b c * +
* a b + c *

## Evaluating Reverse Polish Notation
To evaluate an expression written in Reverse Polish notation, read from left to right, keeping track of the operands. When an operator is reached, evaluate using the most recent operands and add the result to the list of operands.

For example, given the expression `5 3 2 * +`, when the first operator, `*`, is reached, apply it to the previous two operands, 2 and 3, which results in a 6. The next operator is `+`, so we apply that to the previous two operands: the 6 which replaced the 3 and 2, and 5, which gives a final result of 11.

This can be implemented using a stack data structure, in which the first elements added ("pushed") are the last elements to be taken out ("popped"). 

Algorithm:

While not at end of expression:
1. Read next element in the expression.
2. If it is an operand, push it onto the stack. 
3. If it is an operation:
    a. Pop the correct number of operands off the stack (ie if it is a unary operator, pop one operand, if it is a binary operator, pop two operands, etc.)
    b. Evaluate the result of the operation using the popped operands.
    c. Push the result onto the stack.

