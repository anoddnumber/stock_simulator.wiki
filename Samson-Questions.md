# Unix/Linux
How can you get basic information about your operating system?
> Use the uname command. Look at the man page for the different type of information it can give you. Use lsb_release for distribution specific information (lsb = Linux Standard Base).

How do you manage processes in Linux?
> top, ps, kill... {todo}

What does the output of ls -l mean?
> First spot is file type, possible values are - (regular file), d (directory), l (symbolic link), p (named pipe), s (socket), c (character device file), b (block device file), D (Door).

Resources:
* https://unix.stackexchange.com/questions/103114/what-do-the-fields-in-ls-al-output-mean

How do man pages work?
> Many commands, config files, and daemons have man pages for them. They're typically located in /usr/share/man. You can use the whereis command to find the location of manpages. man -k or the apropros command can let you search all the man pages for a string. The whatis command will give you a description of a man page. There are 9 sections of man pages listed below:

* 1 Executable programs or shell commands
* 2 System calls (functions provided by the kernel)
* 3 Library calls (functions within program libraries)
* 4 Special files (usually found in /dev)
* 5 File formats and conventions eg /etc/passwd
* 6 Games
* 7 Miscellaneous (including macro packages and conventions), e.g. man(7)
* 8 System administration commands (usually only for root)
* 9 Kernel routines [Non standard]

> Man pages will only show the first section that it sees first. By default, the sections are searched as follow: "1 n l 8 3 2 3posix 3pm 3perl 5 4 9 6 7" (from man's man page). By using man {page_num} {command} you can view a particular man page section.


Resources:
* http://linux-training.be/linuxfun.pdf
* http://unix.stackexchange.com/questions/204501/what-are-the-n-l-3pm-sections-of-the-manual-for

***

How do you assign the return value of a function in bash to a variable?
> The exit code/return value of the previous command is always stored in the $? variable. Trying to assign a return value to a variable manually will just assign what the command outputs to standard out instead of the return value. So, you should assign a variable to $? if you want to save the return value. For example:

    $([ 1 -eq 2 ])
    rtn=$?

Resources:
* http://unix.stackexchange.com/questions/207957/assigning-exit-code-to-a-shell-local-variable

***

What is a Here String?
> A Here String looks like this:

    COMMAND <<< $WORD

> It simply means that $WORD is expanded and fed to the stdin of COMMAND

Resources:
* http://www.tldp.org/LDP/abs/html/x17837.html

***

What the difference between command substitution ("$()") and subshell ("()")?

***

How can you tell the difference between symbolic (soft) links and hard links?
> Symbolic links will always have 777 permissions (they aren't used for anything). If the file that is pointed to doesn't have 777 permissions, and the file that points to it has 777 permissions, it is a soft link. Otherwise, if both have 777 permissions, it is a bit trickier...(need more research).


# URLs/URIs
Here is a URL's structure: 

![URL Structure](http://3.bp.blogspot.com/-4ZilHEohMHE/Vpot9PAXBvI/AAAAAAAADE8/_31afn0kcRU/s1600/url-structure-query-parameter-2.jpg)

***

What's the difference between a URI and a URL?

Resources:

# HTML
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

# CSS
What is the "em" unit?
> It is pretty much the same as percentage when it comes to text size - think of it as the "base text size". The current font size is considered 1 em. So if the font size is 16px and something is 10 em, that means it is 160px.

Resources:
* CSS3 The Missing Manual (book)
* https://www.sitepoint.com/community/t/what-does-em-mean/3482

# Javascript
AJAX Post vs HTML forms?
> AJAX Posts will simply return you the data you want without a page reload (but you can make the page reload if you want in the callback functions). AJAX may be more difficult to maintain than simple HTML forms.

***

What do href="#" and href="javscript:void(0);" mean?
> "#" is the anchor tag that will scroll the page to the HTML element with that particular ID. When written by itself, it will scroll to the top of the page. javascript:void(0) will always return undefined (which is what the void operator does) which makes the browser stay on the same page. This allows developers to put placeholder links on a webpage which they can later bind to other events using javascript.

Resources:
* http://stackoverflow.com/questions/4855168/what-is-href-and-why-is-it-used
* http://stackoverflow.com/questions/1291942/what-does-javascriptvoid0-mean
* http://stackoverflow.com/questions/7452341/what-does-void-0-mean
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/void

# Flask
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
> The application context is a way to get access and manipulate the current application's data. The main motivation behind the existence of an application context is that Flask can be running multiple applications on the same Python process. Without an application context, the programmer would not know which application that is being manipulated.

Resources:
* http://stackoverflow.com/questions/20036520/what-is-the-purpose-of-flasks-context-stacks
* http://flask.pocoo.org/docs/0.11/appcontext/

***

What is the flask.g object?
> It's a special Flask object that allows you to store anything you want on it which will only be valid for a particular request. This means that data stored into flask.g by different requests won't interfere with each other.

Resources:
* http://flask.pocoo.org/docs/0.10/api/#flask.g

***

What are flask signals?
> Signals are a way to notify subscribers of an event. By subscribing to an event, you can attach a function that will be called when that signal is fired.

Resources:
* http://flask.pocoo.org/docs/0.11/signals/

***

What are flashes?

***

What is the static directory for? What type of directory hierarchy does Flask expect?
> The purpose of the static directory is to put static files (i.e. Javascript, CSS, images, etc). After looking in the code, I found that when initializing the Flask object, you specify the static_url_path and the static_folder parameters. By specifying these two parameters, you can customize where Flask looks for your static directory. Furthermore, Flask will create a route like so:

    self.add_url_rule(self.static_url_path + '/<path:filename>', endpoint='static', view_func=self.send_static_file)

> which allows the web application to send GET requests to the static files. Without this route, none of the files in the static directory will be able to be retrieved. A side effect of this is that every file in the static directory will be able to be fetched by the end user if they know the name of the file.

Resources:
* http://exploreflask.com/en/latest/static.html

***

What are blueprints?
> A blueprint is "a set of operations which can be registered on an application". In other words, a blueprint can register multiple routes to itself that contains a collection of static files, templates, etc and be registered to multiple applications.

Resources:
* http://flask.pocoo.org/docs/0.11/blueprints/
* http://exploreflask.com/en/latest/blueprints.html

## Flask-Security
What is a context-processor and what does @security.context_processor do?
> A context-processor is a way to provide a variable/value that can be used in a template - this is not specific to Flask-Security but is a Flask concept. You can even make functions available in templates too. More specifically, a context-processor is a function that returns a dictionary specifying what keys/values should be passed to the template. @security.context_processor is a way to provide new values to all Flask-Security specific views. Flask-Security also provides view specific context processors.

Resources:
* http://flask.pocoo.org/docs/0.11/templating/#context-processors
* https://pythonhosted.org/Flask-Security/customizing.html

# Jinja2

# MongoDB
What is _id?
> _id is the default primary key in MongoDB collections. It is an ObjectId and cannot be deleted.

Resources:
* https://docs.mongodb.com/manual/indexes/#default-id-index
* https://docs.mongodb.com/manual/reference/method/ObjectId/

***

What is BSON?
> BSON is short for binary JSON. It is a data format designed to be lightweight, easily traversable, and efficient. This is the format that MongoDB stores documents.

Resources:
* https://www.mongodb.com/json-and-bson
* http://bsonspec.org/

***

How can you view the indexes of a collection?
> Use the getIndexes() method on a collection. Currently, indexes cannot be modified and must be deleted/recreated. Therefore, it is impossible to change the default primary key/index (_id) because you are not allowed to delete it.

Resources:
* https://docs.mongodb.com/manual/tutorial/manage-indexes/
* https://teamtreehouse.com/community/why-is-one-id-and-the-other-id
***

How can you extract the time out of _id?

# Heroku

# Bootstrap

# Python
Why doesn't Python have private variables?

What do Python @properties do?

Resources:
* https://www.programiz.com/python-programming/property
* http://stackabuse.com/python-properties/

What are magic methods?
> Magic methods are methods starting and ending with two underscores (for example, __init__). These methods are behind the scene methods that are called when certain events or operators are used with the object (__init__ is called when an object is instantiated, __add__ is called when using the + operator, etc). These methods can be overridden to change an object's behavior.

Resources:
* http://www.python-course.eu/python3_magic_methods.php
* http://www.rafekettler.com/magicmethods.html

***

What is a decorator?
> A decorator looks something like this:

    @decorator_name
    def some_method():
        return something

> A decorator allows a programmer to alter the functionality of a method without needing to create a subclass or modify the method's source code. The key thing to realize in order to understand decorators is that a method can be passed around as objects in Python (since they are objects). By putting the decorator above a method, it is equivalent to calling the decorator method with the below method as the argument. For the above example, it is equivalent to the following:

    decorator_name(some_method)

> The decorator function can look something like this:

    def decorator_name(func):
        if condition:
            return different_func
        else:
            return func

Resources:
* http://thecodeship.com/patterns/guide-to-python-function-decorators/
* https://wiki.python.org/moin/PythonDecorators

***

What do __init__.py files do?
> A directory containing __init__.py will be treated as a Python package, otherwise the directory will not be treated as one. In other words, if you want to import files from a directory you made, you need the __init__.py file in that directory. Moreover, __init__.py can be used as a convenience to import packages to be used by packages in that level or to initialize variables that you can use.

Resources:
* http://mikegrouchy.com/blog/2012/05/be-pythonic-__init__py.html
* http://stackoverflow.com/questions/448271/what-is-init-py-for

***

What does the "with" keyword do?
> The "with" keyword makes it easier to write code that typically requires setup and teardown/clean up (syntactic sugar). By using "with", we are calling the __enter__ method before handling code block within the "with" statement. When the block exists, the __exit__ method is called (even when there is an exception). A common usage of the "with" keyword is when dealing with files:

    with open('/path/to/file', 'r') as f:
        read_data = f.read()

Resources
* http://preshing.com/20110920/the-python-with-statement-by-example/
* https://docs.python.org/2/reference/compound_stmts.html#the-with-statement

***

What does the "yield" keyword do?
> The "yield" keyword is used only in generator functions and acts similarly to a return statement. A generator produces values on the fly and so does not store any values in memory. By using "yield", a generator will return the next value a generator function would produce while retaining the state of the generator. This allows the generator to know what value to produce the next time it is called.

Resources:
* http://stackoverflow.com/questions/231767/what-does-the-yield-keyword-do-in-python
* https://docs.python.org/2/reference/simple_stmts.html#the-yield-statement

***

What are **kwargs?
> kwargs stands for keyword arguments. It lets you pass in a dictionary (key value pairs) to a function. The ** unpacks dictionaries. You can pass in key value pairs by itself (i.e. somefunc(key1=value1, key2=value2)) or construct a dictionary first then pass it in (i.e. kwargs = {key1=value1, key2=value2} somefunc(**kwargs)). Also, note that kwargs is just a standard name for the keyword arguments, any other name can be used but kwargs is used by convention.

Resources:
* http://stackoverflow.com/questions/1769403/understanding-kwargs-in-python
* https://docs.python.org/3/tutorial/controlflow.html#keyword-arguments

***

What are tuples?
> A tuple is an immutable collection of data. The syntax looks something like this:

    (element1, element2, element3)

> Tuples are typically used to pack and unpack values together easily/conveniently. For example:

    a = ('str1', 'str2')
    var1, var2 = a

> The first statement assigns a to a tuple (the parentheses are actually optional) and the second statement unpacks the tuple and assigns var1 to 'str1' and var2 to 'str2'

Resources
* http://www.tutorialspoint.com/python/python_tuples.htm
* https://docs.python.org/3/tutorial/datastructures.html

***

What are .pyc files for?
> .pyc files contain byte code. These are typically generated by Python in the same folder of the Python files so that the compilation step can be skipped and the byte code can be interpreted right away by Python's virtual machine.

Resources:
* http://effbot.org/pyfaq/how-do-i-create-a-pyc-file.htm
* http://stackoverflow.com/questions/2998215/if-python-is-interpreted-what-are-pyc-files

# Github
How do you clone a repository?
> Using the URL provided by git won't work right off the bat sometimes. Instead of using git@github.com ... use something like this: git clone https://github.com/anoddnumber/OSHomework.git

What is a pull request?
> A pull request is a way to tell the owner of a project about changes you made to their project. The changes can be reviewed by an owner and then merged into the project. Any additional commits to the branch which the pull request was created from will be reflected in the pull request, which makes adding additional fixes easy.

Resources:
* https://help.github.com/articles/using-pull-requests/

# Project
What encryption cipher is used to encrypt user passwords?
> We currently (as of 7/28/2016) use SHA-512. It isn't a particularly strong cipher and we may need to change it later (we would need to investigate other Flask-Security options). This is where we set it in the code:

    app.config['SECURITY_PASSWORD_HASH'] = 'sha512_crypt'

***

How do users stay logged in? (authentication token/cookies/query string parameter?)

# Stocks/Economics
Why do recessions occur and what happens when they occur?
> A recession is a slow down of economic activity. A "soft" definition of a recession that many use is 2 successive quarters of decreasing Gross Domestic Product (GDP). In other words, people, in general, spend less. This usually results in fewer jobs, more layoffs, and stock prices dropping. Inflation can be a major cause of recessions because it causes prices to increase - making more products and services less available to consumers. Consumers will therefore spend less and the economy will slow down.

***
What is dividend yield?

***

Why are there after hours trading/extended hours?
> These extra hours are used by investors to put in trades after viewing earnings reports. They exist because there is enough demand during those times (7-9:30 AM and 4-6:30 PM EST). They did not exist before since stocks were not traded electronically until relatively recently.

Resources:
* https://www.reddit.com/r/investing/comments/17e7ly/why_is_there_after_hours_trading/

***

What is Market Capitalization?

***

What is Price to Earnings ratio?


# MongoEngine
# Chrome Dev Tools
What can the Network Panel do?

Resources:
* https://developers.google.com/web/tools/chrome-devtools/profile/network-performance/resource-loading#view-network-timing-details-for-a-specific-resource

***

General Resources:
* https://developers.google.com/web/tools/chrome-devtools/?hl=en

# AMCharts

General Resources:
* http://docs.amcharts.com/3/
* https://www.amcharts.com/knowledge-base/

# DNS
What type of DNS Records are there and what's the difference?

***
How does DNS work?
> First, you have to register your domain at a Domain Registrar. A Domain Registrar contains a mapping from your domain to your nameservers. A nameserver manages DNS records.

Resources:
* https://pressable.com/blog/2014/12/04/dns-management-basics/
* http://www.netregistry.com.au/support/understanding-dns/

# Java

What is CLASSPATH?
> A class path is an environment variable (CLASSPATH) that is like the PATH environment variable. It tells java where to look for classes. The CLASSPATH environment variable only needs to be set when you compile and run java programs via command line. Eclipse and other IDEs have their own way of setting the class path.

What are servlets?
> Servlets are programs that run on servers.

Resources:
* http://www.fredosaurus.com/notes-java/background/02programs.html

# Spring (Java)

What are beans?

A bean is an object that is instantiated, assembled, and otherwise managed by a Spring IoC container. A bean can be any Java object - it is considered a bean as long as it is managed by a Spring IoC container.

Resources:
* https://www.tutorialspoint.com/spring/spring_bean_definition.htm
* http://www.journaldev.com/2461/spring-ioc-bean-example-tutorial

***

What is the Spring IoC (Inversion of Control) container?

Resources:
* http://www.journaldev.com/2461/spring-ioc-bean-example-tutorial

***

General Spring Resources:
* http://docs.spring.io/spring/docs/current/spring-framework-reference/html/

# Arbitrary Notes
The hostname command gives the name of the current host. There are usually 2 forms, the short form (use --short) is typically used but the hostname can be the same as the fully qualified domain name (FQDN), which you can get using --fqdn.

***

Youtube-dl

1) Download a playlist and convert files to an audio format:

    youtube-dl --ignore-errors --extract-audio --audio-format mp3 https://www.youtube.com/playlist?list=PLS2-6qZTlY8MPJge1GnRfNFVCzo3OVd4O

2) Download a video for the audio

    youtube-dl -x --audio-format mp3 "{youtube_link}"

Resources:
* https://github.com/rg3/youtube-dl/

***

Renaming files - use the rename command:

The following will rename all files in a directory by replacing the last dash and everything after it in each file name with ".mp3"

    rename -n 's/-(?!.*-).*/.mp3/' *

***

Chromium in VirtualBox, Ubuntu

Chromium won't render properly unless you add --use-gl=angle to all the Exec lines in /usr/share/applications/chromium-browser.desktop. Or you can start it up via command line:

    google-chrome --use-gl=angle

Resources:
* http://askubuntu.com/questions/767623/chromium-chrome-is-black-in-ubuntu-16-04

***

Sound in VirtualBox

Make sure to use Intel HD Audio from Settings -> Audio

***

How do you download a website?

    //The -k is needed to convert the links properly
    wget -p -k {website_url}

***

Sed - This is an example to add tags to the front/end of each line, etc

    sed '2,$ s:^:<li>:;2,$ s:$:</li>:;1 s:^:<li>:;1 s/$/<ol style="list-style: lower-alpha;">/' tmp | sed $'$ s:$:\\\n</ol>\\\n</li>:'