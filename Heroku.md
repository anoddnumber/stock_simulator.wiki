Using Heroku to deploy our app for now.https://infinite-springs-69471.herokuapp.com
http://stackoverflow.com/questions/17260338/deploying-flask-with-heroku

For DB hosting: https://mlab.com/home?newAccount=1 

mlab setup - https://devcenter.heroku.com/articles/mongolab

mlab database dashboard - https://www.mlab.com/databases/heroku_jnccm4lq#collections

To view logs, use heroku logs -t (-t is for --tail to continuously view logs) inside the app folder (/Users/samsonwong/Documents/work/workspace/stock_simulator).

To connect to the mLab database: mongo ds021751.mlab.com:21751/heroku_jnccm4lq -u <dbuser> -p <dbpassword>