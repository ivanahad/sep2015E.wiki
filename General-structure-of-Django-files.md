This page will describe the general structures of Django, so that you can know where to find a specific functionality implementation depending on it's purpose.

# Models

## Data models
Each [application](https://docs.djangoproject.com/en/1.9/ref/applications/) contains a file named `models.py`. That file contains the description of the data models used in the [[database|Database data structures]] and related to that application.
For example, the file `players/models.py` will describe the `User`, `UserRegistration` and `Pair` models, while the file `tournament/models.py` will describe `Tournament`, `Pool` and `Match`.

Note: a "model" is one class in a `models` file. It can be seen as one table in a database.

## Data objects operations
Some models also contain operations. These methods should depend exclusively on the data. They are simply ways to get some property or make some change that is inherent to the data object (for example, close a tournament), but that require too much computation to directly update the object though its properties.

# Views

The core of most computations, queries and rendering duties in the application is the `views.py` file of an application. The methods defined in this file are called whenever someone requests a page on the website.

What view is called is defined in the files `urls.py`. Those _should_ pass any request made to an application to one view method in the application, or to a sub-application. they can also parse some parts of the urls and send them as parameters to the method.

The view method itself receive the request (and the related parameters, such as GET or POST method, forms contents, etc), make the needed operations (such as querying the application database, reading or loading forms...) then returns a render for the page based on a [[template|General structure of Django files#Templates]] and the parameters, or redirects the user to another page.

The first "folder" of a request _should be_ the name of the application which contains the view that will generate the page. So, a URL for the application `staff` will start with `<domain>/staff/`.

# Templates

The templates for the website are located in the `templates` folder. They contain the HTML skeleton of each page on the website. They are not complete: they contain parameters (forms, data, URLs...) that will be passed when the rendering is called. However, those files are the one containing the appearance of each page, and only need filling.

The templates are separated in HTML and CSS files, as well as images, scripts... Just like a HTML page. We can hide or format some sections of the page depending on the parameters provided by the render call.

Django templates allows using inheritance. The main files are `templates/site_templates.html` for the user version, and `templates/staff_template.html` for the staff verison. They are extended by the templates in `/templates/<application>/` that might fill the body or edit the navbar, for example.