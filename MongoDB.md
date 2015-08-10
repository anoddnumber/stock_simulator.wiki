We are using MongoDB as our database. We are also using PyMongo to interact with MongoDB (MongoDB APIs) with Python.

MongoDB writes data into the /data/db directory by default (which you have to create). You can create your own data directory somewhere else though (without needing the db directory..I think). This may be better since you don't want to run the database with root privileges (may need root privileges if using /data/db). Use the following command that starts the database which listens on port 27017 by default:

    mongod (if using /data/db)
    mongod --dbpath <path to data directory> (if using different path)

Here are some useful links: <br>
http://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/ - installing MongoDB
https://api.mongodb.org/python/current/tutorial.html - basic tutorial for using MongoDB/PyMongo
https://api.mongodb.org/python/current/ - PyMongo Documentation

