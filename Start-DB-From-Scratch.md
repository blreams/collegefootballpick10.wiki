So, you want to delete your DB and start from scratch? Here are the steps:

1. Delete you DB (look for db.sqlite3 and remove it).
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
