The starter kit is built to connect to MongoDB, as that's currently taught in [the database module](http://cyf-mongodb.com/). If you try to visit the app, in either development or production mode, _without_ a database available, you will see an error like the following:

    failed to connect to server [localhost:27017] on first connect

There are two ways to provide a database, which is configured via [`server/db.js`](https://github.com/textbook/starter-kit-cyf/blob/master/server/db.js):

 - Run MongoDB locally on the default port of 27017. You can see instructions for doing this for various operating systems on [the official website](https://docs.mongodb.com/manual/administration/install-community/).

 - Provide the `MONGODB_URI` environment variable to point to a non-local database like Atlas (see instructions from [lesson 2](http://cyf-mongodb.com/lesson-2/#signing-up-for-mongodb-atlas)) or a local database with non-standard configuration.

## Heroku

When deploying to Heroku using the mLab add-on, the environment variable will be set for you automatically. If you want to use e.g. Atlas with Heroku, you need to set the environment variable yourself per [Heroku's docs](https://devcenter.heroku.com/articles/config-vars).