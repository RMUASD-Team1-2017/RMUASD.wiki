This page will describe how to get this project up and running.

## Getting the code
To get the code, you need to clone the repo from GitHub.
This is done by running the following git command

    git clone https://github.com/RMUASD-Team1-2017/RMUASD.git --recursive
This will download the repo and all the relevant git submodules

If you have cloned without --recursive, you can fetch the submodules by running:

    git submodule init

    git submodule update
This should start a cloning of the different submodules folders. 

## Software requirements
You need to install some software...

### GeographicLib
Mavros needs various geographic libraries, that can be installed by following the guide on [[this|https://geographiclib.sourceforge.io/html/install.html]] site.

The messages for mavros can be downloaded with:

    sudo apt-get install ros-kinetic-geographic-msgs geographiclib-tools 
You need to run the following script located in the mavros package located in mavros/scripts.

    ./install_geographiclib_datasets.sh

The people who wrote the above scripts are apperently slightly retarded, as they have used bash-specific extensions (e.g. [[ ]]), but specifies /bin/sh as the interpreter. Be sure to run the script with bash!. 


### Gazebo
To compile the gazebo simulation you need.

    sudo apt-get install protobuf-compiler

## Run
To run the simulation with appropriate MAVROS link, use the script located in the root of our github repository.

    ./start_uasd_sim

To run the gcs software, source the gcs workspace and run  

    roslaunch aed_gcs_logic gcs.launch