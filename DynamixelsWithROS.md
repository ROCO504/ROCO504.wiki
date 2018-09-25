Here is a basic step by step of what you need to do to get up and running with your new dynamixels: https://github.com/ROCO504/ROCO504/wiki/DynamixelsWithROS

Install the package:

```
sudo apt-get install ros-kinetic-dynamixel-motor
```

Ensure you have a workspace: (skip if you already have one set up that you would like to use)

http://wiki.ros.org/catkin/Tutorials/create_a_workspace

Once you have a workspace, you need to connect to the dynamixel bus: (make sure to take note of the dynamixel id's found)

http://wiki.ros.org/dynamixel_controllers/Tutorials/ConnectingToDynamixelBus

Once you have connected to them, then you can set things up to control them:

http://wiki.ros.org/dynamixel_controllers/Tutorials/CreatingJointPositionController

Now that you can read and control the dynamixels, the next step will be to set all of your id values to something reasonable. These will then be ready for you to control in your own project.

You can use this handy tool to set and configure them, mixcell, which you will need to install. **Note:** Make sure the Dynamixel manager is not running while using this software.

https://github.com/clebercoutof/mixcell