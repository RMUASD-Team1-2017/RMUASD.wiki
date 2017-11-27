# Introduction
## What is Continious Integration?
[Wikipedia](https://en.wikipedia.org/wiki/Continuous_integration) have a quite explanatory article about the concept.
However, it can largely be summarized to the following citation:
> Continuous integration (CI) is a software engineering practice in which isolated changes are immediately tested and reported on when they are added to a larger code base. The goal of CI is to provide rapid feedback so that if a defect is introduced into the code base, it can be identified and corrected as soon as possible. Continuous integration software tools can be used to automate the testing and build a document trail.

We use continious integrations to test, at every commit, if the codebase still builds, and works as expected.
In this project, we use [https://travis-ci.org/](travis) to perform the continious integration.

# Details
## So, how does it all work?
Each time you push code to github, no matter if it is to the master or another branch, a build is triggered at travis. Travis will clone the project, and perform the commands in the .travis.yml file located in the project root.
The build script is very simple. It simply executes docker-compose build to build some docker images, and if the build succeeds, they will be pushed to dockerhub.

## What do I use this for?
When you push code, you can click on the [commit log](https://github.com/RMUASD-Team1-2017/RMUASD/commits/master) and see the build status. Successfull builds will be marked by a checkmark, and failed build by a cross. If you click on the icon, you will go to a build log, and you can see what happend during the build.
You can also get an overview off all performed builds by looking [here](https://travis-ci.org/RMUASD-Team1-2017/RMUASD/branches) If a build fails due to some changes introduced by you, you should probably investigate and fix the issue.

## Wait, what was that about Docker images?
Most of the build goes on inside a [Docker](https://en.wikipedia.org/wiki/Docker_(software)) image. This is done so that we can later push the build to dockerhub for eventually deployment (e.g., it would be easy to just deploy the webapp using docker). Also, the docker image makes sure that we have a clearly defined build environment.

We use docker-compose to build the images. docker-compose is a tool which makes it possible to combine multiple docker images in a network where they interact together.
When we build the images, we performs the commands from the dockerfiles located in software/WebUI and software/gcs_ws.
If you need to modify the build process, please edit these files. They should be fairly self-explanetory. if not, don't feel afraid to ask for help.

## What is dockerhub?
Dockerhub is a free docker registry hosted by Docker Inc. where you can host docker images.
We currently hosts two repos on Dockerhub:
* [stefanrvo/rmuasdweb](https://hub.docker.com/r/stefanrvo/rmuasdweb/)
* [stefanrvo/rmuasd_groundcontrol](https://hub.docker.com/r/stefanrvo/rmuasd_groundcontrol/)

## Unittesting
Some unittests are performed after the build completes successfully to ensure that the system functions as expected.
Optimally, unittests should be created to test each individual part of the system. However, due to time constraints, this has not been done. Instead, the following tests have been implemented:

#### Webapp RabbitMQ functionality
The RabbitMQ functionality in the webapplication is unittested. This is done by publishing certain messages during the test, and observing that the correct entries are created in the database.
### Full system tests
The rest of the tests are not really unittests, but more like full-system tests.
During the build process, four docker containers are created. (The webapplication, the GCS, the OES and the Gazebo simulation). During the tests, these four containers are started and created across a virtual network.

During the test, a mission is created through the web interface by sending the correct post requests. This will cause the web interface to send a mission request through rabbitMQ to the GCS, and thus start the mission.
During the test, the location repported to the web interface is monitored, and it is thus observed if the drone actually performs the requested mission. If the drone has not landed within 10 meters of the goal 10 minutes after the mission began, the test is reported as failed.

### Abort tests
We also test if the correct abort procedure is performed if the fault conditions are triggered.
Right now, we do not test all failure conditions (we should if there is time for it). We only test the behavior of complete GCS failure and complete OES failure.

This is done by stopping the respective container, and observing that the drone performs a RTL.
