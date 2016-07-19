Here is a URL's structure: 

![URL Structure](https://staticapps.org/articles/images/url-anatomy.svg)

#HTML#
What do meta tags do?
> The meta tag is used to store any sort of metadata that the HTML document may want to refer to later on. The tag does not display anything for the user to see but is typically used by machines to understand the page better (for example, search engines or javascript may read and make use of the meta tags). 

Resources:
* http://www.w3schools.com/tags/tag_meta.asp


***


What are data attributes?
> HTML data attributes are attributes that start with "data-". They allow us to store any sort of extra information we want in an HTML element. We can retrieve the data through Javascript by first retrieving the element, then accessing the attribute, an example would be:

    var variable = document.getElementById('some_id');
    variable.dataset.columns (where columns is the attribute name after the "data-");

> or with Jquery:

    $('selector').data().attribute_name;

> You can also access it through CSS:

    some_selector {
        some_property: attr(data-attribute-here);
    }

Resources:
https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Using_data_attributes

#CSS#

#Javascript#

#Flask#
What is a route?

> A route is a mapping from a URL to the code responsible for generating the associated HTML. In Flask, you can map a URL to a method by using @app.route(), for example 

    @app.route('/') 

> or 

    @app.route("/stock/<symbol>", methods=['GET']) 

> (which also specifies the type of HTTP request it expects, which is a GET request in this case). 

> Alternatively, you can use the add_url_rule(rule, endpoint=None, view_func=None, **options) method, which is what app.route actually calls internally.

Resources: 

* https://jeffknupp.com/blog/2014/03/03/what-is-a-web-framework/
* http://flask.pocoo.org/docs/0.11/quickstart/#routing
* http://flask.pocoo.org/docs/0.11/api/#flask.Flask.add_url_rule

***

What does the app object do?

> The app object (aka Application Object) implements a Web Server Gateway Interface (WSGI) application. This object is the central object of the web application - it is where you would register view functions, URL rules, template configuration, etc. 

Resources:
* http://flask.pocoo.org/docs/0.11/api/

***

What is the application context?

#Jinja2#

#MongoDB#

#Heroku#

#Bootstrap#

#Python#
What are magic methods?
> Magic methods are methods starting and ending with two underscores (for example, __init__). These methods are behind the scene methods that are called when certain events or operators are used with the object (__init__ is called when an object is instantiated, __add__ is called when using the + operator, etc). These methods can be overridden to change an object's behavior.

Resources:

* http://www.python-course.eu/python3_magic_methods.php
* http://www.rafekettler.com/magicmethods.html

***

What is a decorator?

What do __init__.py files do?

#Github#
What is a pull request?