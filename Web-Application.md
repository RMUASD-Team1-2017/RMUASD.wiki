We use [Django](https://www.djangoproject.com/) to create the web UI for both the user facing functionallity, as well as the Ground control interface.

The Django code have been split into a sepperate [repo](https://github.com/RMUASD-Team1-2017/WebInterface), and is added as a submodule in the main repo.

To get the django server up and running, follow these instructions:

## Requirements
* Python 3 (tested with 3.6, but will probably work with 3.5 too. We will setup a CI system to test on different versions later.)
* python3-venv

## Installation
* Clone the code
* Set up a virtualenv for the project
`virtualenv -p /usr/bin/python3.6`~/django_venv


* source the virtualenv
`source ~/django_venv/bin/activate`
* install requirements
` pip install -r requirements.txt`
* Run the Django server from where you cloned the code to
`python manage.py runserver`
You can now access the server on 127.0.0.1:8000


## Information to show the "user"
### Need to know
* Is the drone on the way?
### Nice to know
* Current drone position
* ETA

## Information to show the "control conter"
### Need to know
* Status / health of the drone
* Current position
* Abort mission (maybe multiple levels of abort)
* Mission information
### Nice to know
* Log of missions