## Overview
TOUGH library provides C++ API to humanoid robots supported by IHMC controllers. The code is tested on Valkyrie R5 (branch: ihmc-0.8.2), srcsim (tag: 0.1a), and atlas in SCS simulator(tag: 0.1a). The default branch is in active development and may not work as expected. 

## Installation
Install the dependencies
```
sudo apt-get install ros-indigo-moveit-full ros-indigo-sbpl ros-indigo-humanoid-nav-msgs ros-indigo-map-server ros-indigo-trac-ik* ros-indigo-multisense-ros ros-indigo-robot-self-filter ros-indigo-octomap ros-indigo-octomap-msgs ros-indigo-octomap-ros ros-indigo-gridmap-2d
```

Download humanoid-navigation package in the catkin workspace from [this location](https://github.com/ninja777/humanoid_navigation).

## Directory Structure

### tough_bringup
 Provides launch files to start up various components required for nodes that use TOUGH

### tough_common
 This package hosts the global constants available for use. The constants include frame names, joint names, joint limits, etc.
 
### tough_control
 This package contains interface classes for all the controllers. Each controller has a test_<controller> file that provides an example usage of the controller.  

### tough_motion_planners
 This package hosts a cartesian planner using trac-ik and move-it. To use this planner, move-it configs [located here](https://github.com/WPI-Humanoid-Robotics-Lab/tough_moveit_configs) are required.

### tough_navigation
 If a 2D map is hosted on /map topic, this package can be used to plan footsteps from current location to any goal pose on the map. Multiple examples of how to use it programmatically are present in the src directory  

### tough_perception
 Code developed during DARPA Robotics Challenge by the [WPI-CMU team](http://drc.wpi.edu/) for perception was used as baseline for development of this package. It provides images and pointcloud from multisense sensor. Utilities included in this package are laser assembler, walkway filter, robot filter, and a periodic snapshotter of pointcloud.    