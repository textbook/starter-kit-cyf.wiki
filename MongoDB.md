The starter kit is built to connect to MongoDB, as that's currently taught in the database module. 

There are two ways to provide a database, which is configured via [`server/db.js`](https://github.com/textbook/starter-kit-cyf/blob/master/server/db.js):

 - run MongoDB locally on the default port of 27017. You can see instructions for doing this for various operating systems on the official website: https://docs.mongodb.com/manual/administration/install-community/

 - provide the `MONGODB_URI` environment variable to point to a non-local database like Atlas (see instructions from http://cyf-mongodb.com/) or a local database with non-standard configuration

## Heroku

When deploying to Heroku using the mLab add-on, the env var will he set for you automatically. If you want to use e.g. Atlas with Heroku, you need to set the env var yourself per https://devcenter.heroku.com/articles/config-vars