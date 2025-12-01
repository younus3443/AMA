## What is the form tag?

The **form** tag is used in HTML to create a form where users can enter input.
It is mainly used to collect data (like name, email, password) and send it to a server.

##  How do you add CSS styling in an HTML file?

You can add CSS styling in three ways: inline, internal, or external, to style HTML elements and control their appearance.

Inline CSS: Apply styles directly to an element using the style attribute.

    <p style="color: blue; font-size: 16px;">Hello!</p>

Internal CSS: Place CSS inside a style tag within the head section.

    <head>
      <style>
        p { color: blue; font-size: 16px; }
      </style>
    </head>

External CSS: Link an external .css file using the <link> tag.

    <head>
      <link rel="stylesheet" href="styles.css">
    </head>

## What is the purpose of the UNIQUE constraint?

The UNIQUE constraint ensures that all values in a column (or combination of columns) are distinct. This prevents duplicate values and helps maintain data integrity.
## How do you perform pattern matching in SQL?

SQL supports pattern matching mainly with LIKE (and NOT LIKE) using wildcards—% for any-length string and _ for a single character.

PostgreSQL has case-insensitive ILIKE, SIMILAR TO, and regex operators (~, ~*), MySQL/SQLite offer REGEXP/REGEXP_LIKE, and all allow an optional ESCAPE clause to treat % or _ as literals.


## How many ways an HTML element can be accessed in JavaScript code? 

There are four possible ways to access HTML elements in JavaScript which are:

- getElementById() Method: It is used to get the element by its id name.
- getElementsByClass() Method: It is used to get all the elements that have the given classname.
- getElementsByTagName() Method: It is used to get all the elements that have the given tag name.
- querySelector() Method: This function takes CSS style selector and returns the first selected element. 

## What are undeclared and undefined variables?

- Undefined: It occurs when a variable is declare but not assign any value. Undefined is not a keyword.
- Undeclared: It occurs when we try to access any variable which is not initialize or declare earlier using the var or const keyword. If we use 'typeof' operator to get the value of an undeclare variable, we will face the runtime error with the return value as "undefined". The scope of the undeclare variables is always global. 
## What’s the return-value difference between x++ and ++x?

Both increment, but return different values.

- x++: post-increment → returns the old value, then increments.
- ++x: pre-increment → increments first, then returns the new value.

## What is a higher-order function in JavaScript?

- A higher-order function is a function that:

takes another function as an argument

**or**

- returns a function

Examples:

array.map()
array.filter()
setTimeout()

## What is the BETWEEN keyword in SQL?

The BETWEEN keyword is used to filter records within a range (inclusive of both start and end values).

    SELECT * FROM table_name
    WHERE column_name BETWEEN value1 AND value2;

## What is a nested function in JavaScript?

A nested function is a function defined inside another function.

**Example:**

    function outer() {
        function inner() {
            console.log("I am inner");
        }
        inner();
    }
    outer();

## Difference Between var and let
1. Scope

- var → function-scoped

- let → block-scoped ({ })

    if (true) {
      var a = 10;
      let b = 20;
    }
    console.log(a); // 10
    console.log(b); // ❌ Error (b is block-scoped)

2.Redeclaration

- var can be redeclared

- let cannot be redeclared in the same scope

3.Behavior in loops

- var leaks outside the loop

- let stays inside the loop

## Similarities between let and const
1. Both are block-scoped

They work only inside the { } block where they are declared.

        {
      let a = 10;
      const b = 20;
    }
    console.log(a); // ❌ Error
    console.log(b); // ❌ Error

  2.Both are NOT added to the window object

  3.Both are hoisted but NOT initialized (TDZ)

  4.Both prevent accidental redeclaration


