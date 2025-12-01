## What is the CSS box model?

The CSS box model describes how every HTML element is treated as a rectangular box made of:

**Content** – text/image inside

**Padding** – space around content

**Border** – line surrounding padding

**Margin** – space outside the border

It helps control layout, spacing, and element size.

## Why is the use of WHERE in SQL?

The WHERE clause is used to filter records in SQL based on a condition.

Example:
    
    SELECT * FROM employees WHERE salary > 50000;

## What is the difference between <link> and <a> tag?

    | Tag          | Purpose                                                       |
    | ------------ | ------------------------------------------------------------- |
    | **`<link>`** | Connects external resources (CSS, favicon). Used in `<head>`. |
    | **`<a>`**    | Creates a hyperlink the user can click. Used in `<body>`.     |



## How to see the HTML code of any website?

You can view a site’s HTML using:

**Right-click → Inspect / Inspect Element**

**Right-click → View Page Source**

Keyboard shortcuts:

Windows: Ctrl + U

Mac: Cmd + Option + U

## What are decorators (Python)?

A decorator is a function that modifies another function's behavior without changing its code.
Used for logging, authentication, timing, etc.

**Example:**

    def deco(func):
        def wrapper():
            print("Before")
            func()
        return wrapper


## What is namespace in Python?

A namespace is a container that maps names to objects.

Examples of namespaces:

- Local

- Global

- Built-in

- Module/class namespace

It prevents name conflicts.

## Difference between @classmethod and @staticmethod

**class method :**
Class Method directly operates on the class itself and not on instance, it takes cls as the first parameter and defined with @classmethod.

    Example: @classmethod def method(cls): 

**static method :**
Static Method does not operate on an instance or the class and takes no self or cls as an argument and is defined with @staticmethod.

    Example: @staticmethod def method(): align it and dont bolod anything and not bullet points

## Explain anti‑joins

An anti-join returns rows from one table (the “left”) that have no matching rows in another table (the “right”) based on a join condition—i.e., “in A but not in B.” It’s commonly expressed as a LEFT JOIN followed by WHERE right.pk IS NULL, or with a semi-join style predicate like NOT EXISTS.

## What are the main types of SQL commands?

SQL commands are broadly classified into:

- **DDL** (Data Definition Language): CREATE, ALTER, DROP, TRUNCATE.
- **DML** (Data Manipulation Language): SELECT, INSERT, UPDATE, DELETE.
- **DCL** (Data Control Language): GRANT, REVOKE.
- **TCL** (Transaction Control Language): COMMIT, ROLLBACK, SAVEPOINT.

## What is a trigger in SQL?

A trigger is a set of SQL statements that automatically execute in response to certain events on a table, such as INSERT, UPDATE, or DELETE. Triggers help maintain data consistency, enforce business rules, and implement complex integrity constraints.

- Types: BEFORE or AFTER triggers (depending on DB).
- Uses: Enforce business rules, maintain audit logs, check data consistency.

## What are scalar functions in SQL?

Scalar functions return a single value.

**Examples:**

String functions: UPPER(), LOWER(), LEN()

Numeric: ABS(), ROUND()

Date: GETDATE(), DATEADD()


## What is the difference between UNION and UNION ALL?
UNION combines results from two (or more) SELECTs and removes duplicates (it performs a DISTINCT across all columns), which adds sorting/hash work and can be slower.

UNION ALL keeps duplicates and usually runs faster because it simply appends result sets.

**Example:**

    SELECT Name FROM Customers  
    UNION  
    SELECT Name FROM Employees

**Example:**

    SELECT Name FROM Customers  
    UNION ALL  
    SELECT Name FROM Employees;
