** NOTE: Below are legacy instructions, for latest kits and ROS, see: https://github.com/ROCO504/ROCO504/wiki/DynamixelsWithROS

The step below has already been done on the Ubuntu partitions in SMB303B:

* Install Arduino (if needed), FTDI drivers (if needed), and the Arbotix code for Arduino: http://learn.trossenrobotics.com/arbotix/7-arbotix-quick-start-guide

For SMB303B computers start here:   
 
1. See <a href="https://github.com/mstoelen/ROCO504/wiki/Using-Arduino-in-SMB303B"> this</a> page for information on the Arduino setup in SMB303B. Make sure you can launch Arduino ok. **Note:** Please use version 1.0.6 of Arduino, see above link for info.

2. Set baud rate and give unique IDs to all servos. 
    * Follow steps here: http://learn.trossenrobotics.com/arbotix/arbotix-getting-started/1-setting-dynamixel-ids-with-the-dynamanager.html
    * Note especially the step for uploading the 'ROS' sketch to the Arbotix-m before trying to use the Dynamanager (from the Arduino GUI)
    * Label each servo with the corresponding ID you set through Dynamanager
3. You can now daisy-chain multiple servos together, and control them via either:
    * **Recommended:** Create your own ROS nodes (in Python, C, ++). Connect to the Arbotix-m via USB and publish/subscribe to topics from the Arbotix ROS package. See more info here: https://github.com/mstoelen/ROCO504/wiki/Using-ROS-with-Arbotix
    * **Less coding:** Control the Dynamixel servos through Matlab (and Peter Corke's toolbox) via USB cable: 
https://github.com/ROCO504/ROCO504/wiki/Controlling-Dynamixels-from-Matlab
    * **Python galore:** Write Python code to interface with the 'ROS' sketch on Arbotix-m via USB cable
    * **Low-level:** Write your own controller in Arduino for the Arbotix-m
4. Anxious to see the servos moving? Try uploading the 'AXSimpleTest' sketch, which should move the servo with ID 1 through its joint range. In SMB303B: File -> Sketchbook -> Arbotix Sketches -> Test Sketches -> AXSimpleTest.