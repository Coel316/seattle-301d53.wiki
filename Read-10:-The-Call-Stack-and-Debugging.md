A call stack is a mechanism for an interpreter (like the JavaScript interpreter in a web browser) to keep track of its place in a script that calls multiple functions.

An example of call stack is below:
function greeting() {
   // [1] Some codes here
   sayHi();
   // [2] Some codes here
}
function sayHi() {
   return "Hi!";
}

// Invoke the `greeting` function
greeting();
____________________________________________________________________________________
The call stack is primarily used for function calls.

In the call stack execution is done one at a time and from top to bottom.

The data structure that regularly uses the call stack is the last In, First Out (LIFO) principle to temporarily store and manage function calls.

Below is how a call stack handle function calls:
function firstFunction(){ console.log("Hello from firstFunction");}
____________________________________________________________________________________
Error messages tell you something is wrong.

There are different types of errors.  Some are:
1.  Reference errors.
2.  Syntax errors
3.  Range errors.
4.  Type errors.
