What is scope? Your explanation should include the idea of global vs. block scope.
A scope is a set of rules that define which parts of the code can access a particular variable. In other words, scope determines the visibility of variables and other resources in areas of the code. A global scope is available everywhere in the code and all scripts and functions on a web page can access it. A block scope is the area within if, switch conditions or for and while loops. Whenever {curly brackets} are present, it is a block. As previously mentioned, global scope is available everywhere in the code, whereas, block scope is only present within curly brackets. 

Why are global variables avoided?
Global variable are avoided because they tend to make unintended side effects in a program more likely. They can cause variable naming collisions, security issues and a slower program.

Explain JavaScript's strict mode
JavaScript's strict mode is declared by adding "use strict"; to the beginning of a script or a function. Declared at the beginning of a script, it has global scope. Strict mode gives the developer error feedback on why a specific code could not be executed. 

What are side effects, and what is a pure function?
A side effect is any application state change that is observable outside the called function other than its return value. Some examples of side effects are logging into the console, writing to the screen, writing to a file and writing to a network. A pure function is a function which given the same inputs, always returns the same output and has no side effects. 