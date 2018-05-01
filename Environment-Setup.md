# Prerequisites
* [Python3](https://stackoverflow.com/questions/42662104/how-to-install-pip-for-python-3-6-on-ubuntu-16-10)
* [ROS kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu) (tested on kinetic 1.12.13, Ubuntu 16.04)
* [Turtlebot Packages](http://wiki.ros.org/turtlebot_stage) (instructions are for indigo, need to be altered a bit for kinetic distro)
* [Catkin](http://wiki.ros.org/catkin#Installing_catkin)
* [Pillow](https://pillow.readthedocs.io/en/5.0.0/installation.html)

# Installation
To install ROS Turtlebot Packages in Kinetic use ([reference](http://wiki.ros.org/turtlebot_stage))
```
sudo apt-get install ros-kinetic-turtlebot ros-kinetic-turtlebot-apps ros-kinetic-turtlebot-interactions 
ros-kinetic-turtlebot-simulator ros-kinetic-kobuki-ftdi ros-kinetic-ar-track-alvar-msgs
```
To install Pillow
```
pip install Pillow
```
To install catkin use ([reference](http://wiki.ros.org/catkin#Installing_catkin))
```
sudo apt-get install ros-kinetic-catkin
```
To setup a catkin workspace use: ([reference](http://wiki.ros.org/catkin/Tutorials/create_a_workspace))

**Note: Make sure your catkin workspace is at ~/catkin_ws otherwise the code may not work properly**
```
source /opt/ros/kinetic/setup.bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make
source devel/setup.bash
```
Clone our repo into a file location of your choice (instructions save it to downloads folder)
```
cd ~/Downloads
git clone https://github.com/AmyPhung/SLAM-SoftDes-Final-Project.git
```
Move the nav_turtle folder into your new catkin workspace
```
cd ~/Downloads/SLAM-SoftDes-Final-Project
mv -r nav_turtle ~/catkin_ws/src/nav_turtle
```
Catkin make package
```
cd ~/catkin_ws
catkin_make
```
If there are a lot of errors with other unused packages, you can use `catkin_make -DCATKIN_WHITELIST_PACKAGES="nav_turtle"` to only catkin_make this package. To reset this, use the command `catkin_make -DCATKIN_WHITELIST_PACKAGES=""`
