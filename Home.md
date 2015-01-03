# Development
## JDK

We use Java 8.

By default, spring security uses a 256-bit key for encryption. This is not permitted by the JDK by default, which supports up to 128-bit keys only (due to US export restrictions).

To solve this, download local_policy.jar & US_export_policy.jar jars from Oracle ([Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files 8 Download](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html)) and replace them in jdk_path/jre/lib/security/. Make sure you restart the application server for the changes to take effect.

## Java 8, OSX and Maven
Make sure the environment variable JAVA_HOME is set, e.g. by adding
```
export JAVA_HOME=`/usr/libexec/java_home` 
``` 
to your .bash_profile.

## Find dependency updates
```
mvn -N versions:display-property-updates
```

# Scripts

## Setup
**Python 2.7 only for now!**  
Before you proceed be sure to setup your local installation of the scripts directory:
* Open a bash in your favorite terminal and cd to `scripts`
* Setup the virtualenv by running `virtualenv pyenv`
  * If you get an error that virtualenv cannot be found install it with pip: `sudo pip install virtualenv`
  * If you don't have pip yet you can get it by running `sudo easy_install pip`
* Cd to `pyenv`
* Run `source bin/activate` to activate the Python virtualenv
* Install the dependencies by running `pip install -r requirements.txt`
* Exit the virtualenv by running `deactivate`

## PostgreSQL
* Install server locally for development: http://www.postgresql.org/
* Server should be available under `localhost:5432``
* Once you installed the server setup the fueloptim user:
  * In your favorite bash terminal cd to the python scripts directory
  * From the terminal run `./managedb.py setupuser | psql postgres`
* Recommended administration tool: http://www.pgadmin.org/
* We use the following postgres extensions: [uuid-ossp](http://www.postgresql.org/docs/9.3/static/uuid-ossp.html), [cube](http://www.postgresql.org/docs/9.3/static/cube.html), [earthdistance](http://www.postgresql.org/docs/9.3/static/earthdistance.html). managedb.py activates them for you.

## (Re-) create database
* Use the `managedb.py` script provided in the python scripts dir. Your new favorite command: `./managedb.py -f reset` - refer to `./managedb.py --help` for details

## Schema Dump
```
pg_dump -U uht --schema-only --no-acl --exclude-table=schema_version uht > uht-persistence/src/main/resources/db/migration/V0_1/V0.1.01__Init_Schema.sql
```

# Release management

## Make a release
Go to root directory, run ```fab release``` and follow the instructions.

## Make a deployment
Go to root directory, run ```fab deploy``` and follow the instructions.