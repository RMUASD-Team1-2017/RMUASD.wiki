Clone and compile Gazebo
    
    git clone https://github.com/PX4/Firmware.git
    cd Firmware
    git submodule update --init --recursive
    make posix_sitl_default gazebo

If the compiler fails try:

    cd Tools/sitl_gazebo
    git reset --hard 58fb126

And make again

