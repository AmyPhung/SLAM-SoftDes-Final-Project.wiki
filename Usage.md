# To run simulation
# To run robot and simulation
# To run turtlebot and build a map only

Navigate to your ```/catkin_ws/src```, clone ```turtlebot_apps``` and ```openni_camera``` for running the turtlebot and connecting to the Kinnect.

```
git clone https://github.com/turtlebot/turtlebot_apps.git
git clone https://github.com/ros-drivers/openni_camera.git
catkin_make
``` 
To start the robot, on the master node (the robot machine) run the following commands on two terminals:
```
roscore
roslaunch turtlebot_bringup minimal.launch
```

To visualize the laser scan in rviz, run the following commands:
```
roslaunch turtlebot_bringup 3dsensor.launch
roslaunch turtlebot_rviz_launchers view_navigation.launch
```
To build a map with ```gmapping```, install the Ros package [gmapping](http://wiki.ros.org/gmapping) and run the following command instead of ```3dsensor```:

```
sudo apt-get install ros-kinetic-slam-gmapping
roslaunch turtlebot_navigation gmapping_demo.launch
```

Drive the robot with the following command:
```
roslaunch turtlebot_teleop keyboard_teleop.launch
```

When finish, save the map data with the following command:
```
rosrun map_server map_saver -f /folder/of/your/own/choosing
```


# How to change maps