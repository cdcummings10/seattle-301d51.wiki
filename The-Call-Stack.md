# The Call Stack

JavaScript is a single-threaded engine with a single call stack.  This means that functions are done one at a time using the Last In First Out (LIFO) principle. This means that the last function that is pushed into the stack is the first one to execute.

This isn't a stack for the whole JavaScript file.  JavaScript is still run top to bottom in code. The call stack refers to when a function or line or code has multiple parameters in it.

![the stack](https://www.cs.cmu.edu/~adamchik/15-121/lectures/Stacks%20and%20Queues/pix/stack.bmp)

If you look at a function `firstFunction(secondFunction(thirdFunction()))`, the thirdFunction() is the last one in, so it is the first one resolved in the order. The secondFunction() is next and the firstFunction() is last.

## Stack Overflow

A stack overflow is when a recursive function calls itself over and over without an exit. An error will be thrown after a certain amount of time, as browsers or hosts have a maximum call stack.