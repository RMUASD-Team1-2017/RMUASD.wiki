On the Embedded onboard system, a python application runs which connects both to the rabbitmq server (through GSM) and to the PX4 flight controller.

#### Connection to gazebo

For the embedded platform to connect to the gazebbo simulator, we need to do the following:

* Connect Gazebo to a serial port

Gazebo have an option to connect to a serial port where it can stream mavlink over.

If you run ./start_uasd_sim serial it will attach to /dev/ttyPX4 instead of udp

Before running that, create a link with socat. For pseudotty do

  sudo socat -d -d  pty,link=/dev/ttyPX4,rawer,b57600 pty,link=/dev/ttyPX4_out,rawer,b57600

For real tty, do (change ttyUSB0 if it is named otherwise on your pc)
 
  sudo socat -d -d  pty,link=/dev/ttyPX4,rawer,b57600 /dev/ttyUSB0,rawer,b57600

* Connect the board to the computer running gazebo

Connect to UART_B