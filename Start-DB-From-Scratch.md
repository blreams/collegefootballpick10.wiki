So, you want to delete your DB and start from scratch? Here are the steps:

1. Delete you DB (look for db.sqlite3 and remove it).
1. Use migrate to create new blank DB.
    ```$ python manage.py migrate```
1. Create cachetable.
    ```$ python manage.py createcachetable```
1. Create a superuser so you can access admin.
    ```$ python manage.py createsuperuser```
1. Populate the DB (BEWARE, THIS CAN TAKE A LONG TIME)

    ```$ python stage_history.py```

or, Start a python shell and invoke main()

    >>> import stage_history as sh
    >>> sh.main(2014) # This will only populate one year
    >>> sh.main([1997, 2000]) # This will only populate years 1997 and 2000
    >>> sh.main(range(2008, 2011)) # This will only populate 2008, 2009, 2010

    >>> # The following command will populate two random players for week 1 of 2014.
    >>> sh.main(years=2014, playersperyear=2, weeks=1)
