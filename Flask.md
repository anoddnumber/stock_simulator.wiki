We are currently using Flask to retrieve data from the server.

Here is the webpage for it: http://flask.pocoo.org/

#Useful Commands
This is useful for needing to close a Python socket: http://stackoverflow.com/questions/7703797/need-to-close-python-socket-find-the-current-running-server-on-my-dev-environm - find the UID of the process by using

     lsof -i :5000 

then kill the process 

     kill *UID*

#Useful Links
http://flask.pocoo.org/docs/0.10/patterns/apierrors/ - Implementing API Exceptions <br>