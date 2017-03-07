**This concept is take from [Flask](http://flask.pocoo.org/docs/0.12/config/#instance-folders)**

Instance folder contains the run-time configuration settings for things like database connections. It is not submitted in the git repository since it is unique to each deployment.

Inside the instance folder two files should be created: dev.cfg and prod.cfg. These are both python files with key pair values.

The instance folder must be located in two places:
* application/instance
 * An example prod.cfg:
```
DEBUG = False

MYSQL_DB = <secret>
MYSQL_USER = <secret>
MYSQL_PASS = <secret>
```

* scraper/instance
 * An example prod.cfg:
```
DEBUG = False

MYSQL_DB = <secret>
MYSQL_USER = <secret>
MYSQL_PASS = <secret>

LOG_LEVEL = INFO
```
