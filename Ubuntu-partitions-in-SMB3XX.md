The computers in SMB3XX (at least 303B and 307) now dual-boot Windows and Ubuntu 14.04LTS!

Simply restart the computer and select Ubuntu from the GRUB menu with the arrow keys. Note that this is the second menu popping up during the boot sequence. The default is Windows.

The Ubuntu partitions have been setup with the following:
* Robot Operating System (ROS) Indigo
    * Arbotix package: http://wiki.ros.org/arbotix
    * Dynamixel package: http://wiki.ros.org/dynamixel_motor
    * MoveIt! package: http://moveit.ros.org/
* Emacs and Vim editors
* Git
* Cmake 2.8.12.2
* OpenCV 2.4.8
* Arduino 1.0.6 (see details <a href="https://github.com/mstoelen/ROCO504/wiki/Using-Arduino-in-SMB303B"> here</a>)
* Matlab 2016a
    * Robotics System Toolbox (for connecting to ROS): http://uk.mathworks.com/products/robotics/
    * Peter Corke's Robotics Toolbox: http://petercorke.com/Robotics_Toolbox.html

If you need to install further software please ask Martin, a technician, or a teaching assistant.