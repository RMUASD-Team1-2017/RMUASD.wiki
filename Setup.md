This page will describe how to get this project up and running.

## Getting the code
To get the code, you need to clone the repo from GitHub.
This is done by running the following git command

    git clone https://github.com/RMUASD-Team1-2017/RMUASD.git --recursive
This will download the repo and all the relevant git submodules

## Software requirements
You need to install some software...

# Gazebo

## Clone and compile Gazebo
    
    git clone https://github.com/PX4/Firmware.git
    cd Firmware
    git submodule update --init --recursive
    make posix_sitl_default gazebo

If the compiler fails try:

    cd Tools/sitl_gazebo
    git reset --hard 58fb126

Or:

    sudo apt-get install protobuf-compiler

And make again

## Run

Just run the make file in order to launch gazebo

    make posix_sitl_default gazebo

if you want to change the home position, use environment variables.

    export PX4_HOME_LAT=28.452386
    export PX4_HOME_LON=-13.867138
    export PX4_HOME_ALT=28.5
    make posix gazebo

# MavRos

## Install

    sudo apt-get install ros-kinetic-mavlink ros-kinetic-mavros ros-kinetic-mavros-*

    cd <workspace>

    git clone https://github.com/mavlink/mavros
    git clone https://github.com/ros-controls/control_toolbox
    git clone https://github.com/ros-controls/realtime_tools

## Run

    roslaunch mavros px4.launch fcu_url:="udp://:14540@192.168.1.36:14557"