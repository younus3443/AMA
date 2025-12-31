## what is the Use of DISTINCT keyword in SQL?

DISTINCT is used in SQL to remove duplicate values from the result set and return only unique records.

## What is the command run django project?

python manage.py runserver

## What are the aggregation function in sql?

Aggregation functions in SQL are used to perform calculations on multiple rows and return a single summarized value.

Common Aggregation Functions
1. COUNT()
2. SUM()
3. AVG()
4. MIN()
5. MAX()

## What are Atomic Transactions in Django?

An atomic transaction in Django ensures that a block of database operations is treated as a single unit. Either all operations succeed or none are applied, even if an error occurs in the middle.

Atomic transactions in Django ensure that a block of database operations is executed as a single unit. If any operation fails, all changes are rolled back, preserving database integrity. This is done using transaction.atomic() context manager or decorator.

    from django.db import transaction
    from core.models import Book
    def create_books():
    with transaction.atomic():
    Book.objects.create(title="Django 1", author="John", price=500)
    Book.objects.create(title="Django 2", author="Jane", price=600)

## What is SECRET_KEY?

SECRET_KEY is a Django setting used for cryptographic signing, securing sessions, CSRF tokens, and authentication-related data. It must be kept secret because exposing it compromises application security

It is used for:

- Signing cookies

- Password reset tokens

- CSRF tokens

- Session data

If leaked, attackers can:

- Forge sessions

- Bypass CSRF protection

- Reset passwords

Best practices

- Never commit it to GitHub

- Store it in environment variables

## what are the types of Middleware?

Middleware is a layer of code that runs between the request and the response.

- SecurityMiddleware 	
- SessionMiddleware 	
- AuthenticationMiddleware 	
- CsrfViewMiddleware 	
- ClickjackingMiddleware

## What is WSGI?

WSGI (Web Server Gateway Interface) is a standard interface between:

Web servers (Nginx, Apache)

Python web applications (Django, Flask)

It allows Django to communicate with production servers.

```
Browser
↓ HTTP Request
Web Server (Nginx / Apache)
↓
WSGI Server (Gunicorn / uWSGI)
↓
Django (views, models, ORM)
↓
WSGI Server
↓
Web Server
↓
Browser (HTTP Response)
```

## What is the difference between ViewState and SessionState?

- ViewState: It is specific to a single page in a session.
- SessionState: It is user specific that can access all the data on the web pages. 

## What is a higher-order function in JavaScript?

A higher-order function in JavaScript is a function that either takes one or more functions as arguments, or returns a function as its result. These functions allow for more abstract and reusable code, enabling functional programming patterns

For example, map() and filter() are higher-order functions because they take callback functions as arguments.

## What is hoisting in JavaScript?

Hoisting in JavaScript is the behavior where variable and function declarations are moved to the top of their containing scope during compilation, before the code is executed.







## What are Aggregations?

Aggregations are operations that calculate a single summary value from a set of rows in the database.

    Aggregations in Django ORM are functions like Count, Sum, Avg, Min, and Max that summarize data from the database, returning a single value (or dictionary of values) for a QuerySet.

Examples:

- Count how many books exist

- Calculate total price of all books

- Find the highest or lowest price



