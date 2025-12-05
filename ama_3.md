### What is an event in JavaScript?

An event is an action or occurrence that happens in the browser, and JavaScript can respond to it.

Examples of events:

- Clicking a button → click

- Typing in an input → keyup

- Page loading → load

- Mouse moves → mousemove

### What is an Array?

An array is a data structure used to store multiple values in a single variable.

Example:

    let fruits = ["apple", "banana", "mango"];
    console.log(fruits[0]); // apple

### When do we use labels for nested loops in JS?

Labels are used when you want to break/continue a specific loop inside nested loops.

Normally:

    for(...) {
    for(...) {
      break; // only breaks inner loop
    }
    }

But sometimes you want to break the outer loop directly → use a label.

### What are Higher Order Functions in JavaScript?

A Higher Order Function (HOF) is a function that does any one of these:

- Takes another function as an argument
- Returns another function

      function greet(callback) {
        callback();
      }

      greet(function() {
        console.log("Hello!");
      });



### JavaScript single-threaded or multi-threaded?

JavaScript is single-threaded, but it uses asynchronous features to handle multiple tasks efficiently.

JavaScript runs on a single main thread, meaning it executes one command at a time in a sequence.
It was designed this way to simplify programming for the browser and avoid issues like race conditions when accessing the DOM.

### What is the difference between null and undefined in JavaScript?

undefined:

- A primitive value automatically assigned to:
- Uninitialized variables
- Missing function arguments
- Missing object properties

It means: "value not assigned yet"

null:

- A primitive value that you assign intentionally to represent:
- "no value", "empty", or "non-existent"
- It means: "value is deliberately empty"

### What are global variables?
global variables are the variables that define outside of functions. These variables have a global scope, so they can be used by any function without passing them to the function as parameters. 

**Example**

let petName = "Rocky"; // Global Variable
myFunction();

    function myFunction() {
        console.log("Inside myFunction - Type of petName:", typeof petName);
        console.log("Inside myFunction - petName:", petName);
    }

    console.log("Outside myFunction - Type of petName:", typeof petName);
    console.log("Outside myFunction - petName:", petName);

### Types of function in Javascript?

- Function Declaration (Named Function)
  
  Defined with the function keyword.

- Function Expression.

  Function stored in a variable.

- Arrow Function (ES6)

  Shorter syntax.

- Anonymous Function

   A function without a name:

### what are closures?
The closure is created when a child functions to keep the environment of the parent’s scope even after the parent’s function has already executed. The Closure is a locally declared variable related to a function. The closure will provide better control over the code when using them.

### What is called Variable typing in JavaScript?

The variable typing is the type of variable used to store a number and using that same variable to assign a “string”.

    Geeks = 42;
    Geeks = "GeeksforGeeks";


### What is promise?
The Promise object represents the eventual completion (or failure) of an asynchronous operation and its resulting value.

### What is the 'this' keyword in JavaScript?
The this keyword in JavaScript refers to the object that is currently executing the code.

But its value changes depending on how and where the function is called — not where it is written.