We are using MongoDB as our database. We are also using PyMongo to interact with MongoDB (MongoDB APIs) with Python.

#Useful Commands
MongoDB writes data into the /data/db directory by default (which you have to create). You can create your own data directory somewhere else though (without needing the db directory..I think). Use the following command that starts the database which listens on port 27017 by default:

    mongod (if using /data/db)
    mongod --dbpath <path to data directory> (if using different path)

Use the following command to access and manipulate the databases on your computer with MongoDB Shell:

    mongo

To see what databases exist:

    show dbs

To see all information in the users collection

    db.users.find()

More information in the Useful Links section below about mongo shell help.

To delete all documents in a collection (in this case the collection is 'users'):

    db.users.remove({})

To update all documents in a collection (in this case, we update all documents in the users collection to have a property called cash with value 50000):

    db.users.find().forEach(function(item){db.users.update({_id: item._id}, {$set: { cash: 50000 }}) })

To update a specific field:

    db.users.update({"username" : "z"}, {$set: { "stocks_owned.AMZN" : { "670_02" : 4 }}})

To filter when querying:

    db.users.find({"username":"a"}, {"stocks_owned.FB" : 1, _id : 0})

View roles:

    db.getRoles()

Create a role:

    db.runCommand({ createRole: "readWriteUser", privileges:[{resource: {db:"heroku_jnccm4lq",collection:"user"}, actions["find","insert","remove","update"]}], roles:[]})

Grant a role:

    db.runCommand({grantRolesToUser: "heroku_jnccm4lq", roles: [{role: "readWriteUser", db: "heroku_jnccm4lq"}]})

Find the collection where the username is "two" and return only the cash document. Note that _id will be automatically included unless you use _id:0

    db.user.find({"username":"two"}, {cash:1, _id:0})


#Useful Links
http://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/ - installing MongoDB <br>
https://api.mongodb.org/python/current/tutorial.html - basic tutorial for using MongoDB/PyMongo <br>
https://api.mongodb.org/python/current/ - PyMongo Documentation <br>
http://docs.mongodb.org/getting-started/shell/client/ - mongo shell help <br>
https://docs.mongodb.org/manual/tutorial/query-documents/ - mongo query selection help, including embedded documents<br>