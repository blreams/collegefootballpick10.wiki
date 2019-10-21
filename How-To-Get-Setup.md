#### Install python/pip
I'm doing my development on a variety of platforms. I use cygwin under Windows for most of the new development just because I'm comfortable with it. With this setup I can run the development server, play with admin, and run unit/functional tests.

Installing python/pip depends on your environment:
* I'm using various versions of python 2.7
* `apt-get install python-pip`

#### Setting Up virtualenv
1. `pip install virtualenv`
2. `pip install virtualenvwrapper`
3. Put the following in your .bashrc or other startup script:
    * `export WORKON_HOME=$HOME/.virtualenvs`
    * `source /usr/local/bin/virtualenvwrapper.sh`
4. Next you want to create a virtualenv and use it...some useful commands:
```
    mkvirtualenv cdcpool    # This creates the virtualenv in your $WORKON_HOME
    workon cdcpool          # Puts you in the virtualenv
    workon                  # Shows you the available virtualenvs
    deactivate              # Gets you out of the current virtualenv
    rmvirtualenv cdcpool    # Removes the virtualenv (must be deactivated)
```
#### Install requirements
1. Activate your virtualenv
2. `pip install -r requirements.txt`

#### [[Start DB Using Cygwin/sqlite3|Start DB Using Cygwin/sqlite3]]
#### Start DB From Scratch
So, you want to delete your DB and start from scratch? Here are the steps:

1. Delete your DB (look for db.sqlite3 and remove it).
2. Use migrate to create new blank DB.
    ```$ python manage.py migrate```
3. Create a superuser so you can access admin.
    ```$ python manage.py createsuperuser```
4. Populate the DB (BEWARE, THIS CAN TAKE A LONG TIME)
    * ```$ python stage_history.py```
    * or, Start a python shell and invoke main()
        * ```>>> import stage_history as sh```
        * ```>>> sh.main('2014') # This will only populate one year```
        * ```>>> sh.main([1997, 2000]) # This will only populate those two years```
        * ```>>> sh.main(range(2008, 2011)) # This will only populate 2008, 2009, 2010```

#### [[Start DB Using Cygwin/mysql|Start DB Using Cygwin/mysql]]
#### Start DB From Scratch
So, you want to delete your DB and start from scratch? Here are the steps:

1. I was able to get mysql running in cygwin. (see https://www.rafaelhart.com/2015/06/mysql-on-cygwin-2015/)
2. Delete your DB (if you have one). 
  1. start mysql
  2. drop database collegefootballpick10;
  3. create database collegefootballpick10;
3. Use migrate to create new blank DB.
    ```$ python manage.py migrate```
  1. Have had some issues with this, sometimes mysql version specific.
  2. In particular MariaDB (used in cygwin) creates incompatible datetime(6) SQL statements.
  3. See https://simpleisbetterthancomplex.com/tutorial/2016/07/26/how-to-reset-migrations.html
3. Use dbrestore to restore from a production backup.
