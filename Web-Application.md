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

### Topics:
# Beware, the below section is outdated
* Remember, the payload can have more information than described here, but it must have at least the described keys)
* If no value is currently valid for some reason (like, no destination when the drone is in the docking station), just send null/None. 
#### Drone status
Describes the current status of the drone, including its position, ETA (if any), state (flying, landed, standby)
* topic: drone.status
* exchange: drone
* payload: json: { 'current_time' : [%Y/%m/%d_%H:%M:%S], 'position' : {latitude' : [lat], 'longtitude' : [lon]}, 'destination' : { 'goal' {latitude' : [lat], 'longtitude' : [lon]}, 'waypoint' : {latitude' : [lat], 'longtitude' : [lon]} }, 'ETA' : [seconds], 'state' : {'mission_id' : [mission_id], 'mission_state' : [the state] ', 'mission_id' [id]}

#### Mission request
Request a new mission from the mission handler. Upon creating the request, a unique mission id will be created, which relates the mission to the request in subsequent communication.

* topic: drone.mission_request
* exchange: drone
* payload: json: {'mission_id' : [id], 'destination' : {latitude' : [lat], 'longtitude' : [lon]}}