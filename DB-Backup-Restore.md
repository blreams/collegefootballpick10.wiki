#### Database Backup/Restore
I added the package django-dbbackup to requirements.txt along with supporting code in settings.py. I also created a directory called dbbackup parallel to the main collegefootballpick10 directory. This is where db backups will be stored.

To create a database backup:
* `python manage.py dbbackup`

To restore from a database backup:
* `python manage.py dbrestore`

There are additional options for naming backup files or specifying a particular backup to restore from. You can also specify encryption and compression when creating backups.

You can use this to migrate the database from one machine to another. BUT, you cannot migrate from one database type to another. IOW, if you create a backup from a mysql database, you cannot restore to a postgresql or sqlite3 database (or vice versa).

