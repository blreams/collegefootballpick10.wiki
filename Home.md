# Welcome to the collegefootballpick10 Development wiki!
## How To Get Setup
### Install python/pip
I'm doing my development on a variety of platforms. I use cygwin under Windows for most of the new development just because I'm comfortable with it. With this setup I can run the development server, play with admin, and run unit tests. But I cannot reliably run functional tests that require selenium and phantomjs. For that I rely on a separate Ubuntu platform.

Installing python/pip depends on your environment:
* I'm using various versions of python 2.7
* ```apt-get install python-pip```

### Setting Up virtualenv
1. ```pip install virtualenv```
2. ```pip install virtualenvwrapper```
3. Put the following in your .bashrc or other startup script:
    * ```export WORKON_HOME=$HOME/.virtualenvs```
    * ```source /usr/local/bin/virtualenvwrapper.sh```
4. Next you want to create a virtualenv and use it...some useful commands
    * ```mkvirtualenv cdcpool    # This creates the virtualenv in your $WORKON_HOME```
    * ```workon cdcpool          # Puts you in the virtualenv```
    * ```workon                  # Shows you the available virtualenvs```
    * ```deactivate              # Gets you out of the current virtualenv```
    * ```rmvirtualenv cdcpool    # Removes the virtualenv (must be deactivated)```
5. Now you can install requirements
    * ```pip install -r requirements.txt```

## The Models
## The Views

* [Start DB from scratch](Starting DB From Scratch)
* [Querying The Models](Querying)
* [To-Do Items](ToDo)

