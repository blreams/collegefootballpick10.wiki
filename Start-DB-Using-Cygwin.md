## Install mysql in Cygwin
Run the cygwin installer and choose
* mysql
* mysql-server

From the shell run the following commands:

`$ mysql_install_db`

`$ mysqld_safe & # You have to run this each time to start the server in the background`

`$ mysql_secure_installation`

You should follow the suggestions and remove the test database, anonymous users, etc. Use mysqld_safe to start the server and mysqladmin shutdown to stop the server.

## Create database and database user

`mysql> CREATE DATABASE collegefootballpick10;`

`mysql> CREATE USER 'cdcpool'@'localhost' IDENTIFIED BY '<password>';`

`mysql> GRANT ALL PRIVILEGES on collegefootballpick10.* TO 'cdcpool'@'localhost';`

`mysql> FLUSH PRIVILEGES;`

## Install mysqlclient in virtualenv

`$ pip install mysqlclient`

## Prepare virtualenv django to use mysql
* You will need to setup a number of env variables specific to mysql

## Run django management commands

`$ python manage.py check`

`$ python manage.py migrate`

`$ python manage.py dbrestore`

