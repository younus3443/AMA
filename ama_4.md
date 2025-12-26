## What is migration in Django?
In Django, a migration is a file that records changes made to models and applies those changes to the database schema in a controlled and versioned way.


## What does makemigrations do?

makemigrations scans your Django models for changes and creates migration files that describe how the database schema should be changed.

## What is http response?
An HTTP response is the message a server sends back to a client (browser) after processing an HTTP request.

## What are Django URLs?

In Django, URLs define the routing of a web application. They are managed in a urls.py file, which maps URL patterns to specific view functions or classes.

- When a user enters a URL in the browser, Django matches it against the patterns in urls.py.
- If a match is found, the corresponding view is executed and returns a response.
- This makes navigation and request handling organized and modular.

## What are the views of Django?

In Django’s MVT architecture, a view is a function or class that takes a web request and returns a web response.

- The response can be an HTML page, JSON data, XML, a PDF, or even an image.
- Views act as the connection between models and templates, processing data and rendering it to the user.
- They handle business logic and decide what content should be displayed to the client


HTML page converted into objects that JavaScript can control

## What do the commands python manage.py makemigrations and python manage.py migrate do?

- makemigrations: Scans the models in your app and creates migration files based on any changes. These files contain SQL instructions but do not apply them yet.
- migrate: Applies the SQL instructions from the migration files to the database, creating or updating tables as required.

## Define static files and explain their uses.

Static files are used to save files such as CSS, JavaScript, pictures, and other types of static files. We keep them in distinct folders, for as the js folder, which has all of the JavaScript files, and the images folder, which contains all of the images. These files are kept in the static subfolder of the project app. Django provides django.contrib.staticfiles which helps us to manage static files. There are different uses for static files:

- It clarifies the use of file methods and attributes.
- It is platform-independent in many ways, whereas generic files are not.
- Subclasses can be used to extend it.

## What does the settings.py file do?

settings.py is the core configuration file of a Django project. It defines essential settings such as:

- Database configuration
- Static and media file paths
- Installed apps and middleware
- Security keys and API keys
- Logging and other environment-specific options
- It ensures Django knows how the project should run across different environments.




## What is Superuser?

A Superuser in Django is the most powerful user account that has full permissions in the Django Admin interface. Superusers can:

- Create, read, update, and delete any model records.
- Manage other users, including adding staff or assigning permissions.
- Access all sections of the Django Admin panel without restriction.

## Explain the use of Middlewares in Django.

Middleware is a lightweight framework that processes requests and responses globally before they reach the view or after the response leaves the view. Middleware is used to perform tasks such as security, session management, authentication, and CSRF protection.

#### Examples:

- AuthenticationMiddleware: Associates users with requests using sessions.
- CsrfViewMiddleware: Protects against Cross-Site Request Forgery.
- SessionMiddleware: Manages sessions across requests.
- SecurityMiddleware: Provides headers and security improvements.



## What is DOM?

DOM stands for Document Object Model.

It is a programming interface that represents an HTML (or XML) document as a tree of objects, so that JavaScript can read, change, add, or remove elements on a web page.

DOM = HTML page converted into objects that JavaScript can control