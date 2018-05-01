Welcome to the SLAM-SoftDes-Final-Project wiki!
# Describe what the code does

# How the code works

# A* algorithm


# Background

## ROS Navigation Packages
Talk about how we used ROS Navigation Packages to plan out a map.

## A-star algorithm
We start with making a dictionary containing all of the points that are 'obstacles', or the pixels that are black or grey in the image. Then, starting at the initial pixel that the robot is at, we look at the four adjacent pixels. For each one that is available, we add it to a dictionary of open spots and calculate the G value, (the cost to get to that spot), the h value (the euclidean distance estimated to get to the goal), and the f value (the sum of the g and h values). From there, we select the pixel with the lowest F value to search next. If many F values are the same, we prioritize pixels that were recently checked. We add the pixel we just checked to the closed list of pixels that aren't allowed. Then we repeat this process until we arrive at the goal. To get the path, we simply back track, following the pixels with the lowest cost values.
## Stage simulation - using real robot
Talk about how to transitioned the path into a simulation that gives the robot commands to follow the path.
