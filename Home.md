## Overview
TOUGH library provides C++ API to humanoid robots supported by IHMC controllers. The code is tested on Valkyrie R5 (branch: ihmc-0.8.2), srcsim (tag: 0.1a), and atlas in SCS simulator(tag: 0.1a). The default branch is in active development and may not work as expected. ihmc_msgs are different for different versions. Following table gives the corresponding tough tag/branch name for versions of ihmc repo


| ihmc controller version | tough             |
|:-----------------------:| ------------------|
| 0.8.2                   | ihmc-0.8.2        | 
| 0.9.x                   | 0.1a              | 
| 0.11                    | ihmc_msg_upgrade* |  

*under development. We are skipping 0.10 version of ihmc controllers more details [here](https://github.com/ihmcrobotics/ihmc-open-robotics-software/issues/133)

## Installation
### **NOTE:** This installation is for Ubuntu 14.04 and ROS 1 Indigo.
For installing Tough 0.9 or 0.11 with Ubuntu 16.04 and ROS 1 Kinetic, start with these [instructions](https://github.com/WPI-Humanoid-Robotics-Lab/tough/wiki/Tough-0.9-and-part-of-0.11-Installation).

Install the dependencies
```
sudo apt-get install ros-indigo-moveit-full ros-indigo-sbpl ros-indigo-humanoid-nav-msgs ros-indigo-map-server ros-indigo-trac-ik* ros-indigo-multisense-ros ros-indigo-robot-self-filter ros-indigo-octomap ros-indigo-octomap-msgs ros-indigo-octomap-ros ros-indigo-gridmap-2d
```

Download humanoid-navigation package in the catkin workspace from [this location](https://github.com/ninja777/humanoid_navigation).

Clone this repo in your workspace. Assuming ~/indigo_ws is the workspace, replace it with appropriate directory.
```bash
cd ~/indigo_ws/src

# clone humanoid-navigation repo
git clone https://github.com/ninja777/humanoid_navigation.git

# clone tough repo
git clone https://github.com/WPI-Humanoid-Robotics-Lab/tough.git

# build the code
cd ..
catkin_make
```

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

## Examples
#### Sending chest trajectory to the robot
In this example we will write a node to move chest based such that it's roll=0, pitch=10, and yaw=30 degrees in 5 seconds. To start, let's include the header file for ChestControllerInterface.
```cpp
#include <tough_controller_interface/chest_control_interface.h>
```
Now that we have access to the functions to control chest, we should initialize a ChestControllerInterface object in a ros node to call those functions. This needs ros::NodeHandle as a constructor argument.
```cpp
#include <tough_controller_interface/chest_control_interface.h>

int main(int argc, char **argv)
{
    // Initialize a ros node
    ros::init(argc, argv, "test_node");
    ros::NodeHandle nh;

    // Create an object of ChestControlInterface
    ChestControlInterface chestTraj(nh);
```
Now we can call the controlChest function to move the chest in required orientation 
```cpp
float roll = 0.0f;
float pitch = 10.0f;
float yaw = 30.0f;
float duration = 5.0f; 

// change the chest orientation. This is a non-blocking call.
chestTraj.controlChest(roll, pitch, yaw, duration);
```

Putting it all together, we have the following code that moves the robot chest to the specified orientation. 

```cpp
#include <tough_controller_interface/chest_control_interface.h>

int main(int argc, char **argv)
{
    // Initialize a ros node
    ros::init(argc, argv, "test_node");
    ros::NodeHandle nh;

    // Create an object of ChestControlInterface
    ChestControlInterface chestTraj(nh);
    float roll = 0;
    float pitch = 10;
    float yaw = 30;
    float duration = 5.0f; 

    // change the chest orientation. This is a non-blocking call.
    chestTraj.controlChest(roll, pitch, yaw, duration);

    // wait for the robot to move
    ros::Duration(2).sleep();
    ROS_INFO("Motion finished");
    return 0;
}
```
#### Sending Specified Height to Pelvis 
In this example, we will write an example node that makes the robot's pelvis height change to its maximum height, 1.05 meters above the left foot frame.

We will start by including the header file of the Pelvis Interface, so that we can build Pelvis Control Interface objects.

```cpp
#include <tough_controller_interface/pelvis_control_interface.h>
```
Now that we have the ability to create a PelvisControlInterface object in our example and we have access to the methods that will actually move our robot, we should create the object. The constructor of the PelvisControlInterface requires a parameter: a NodeHandle object. Therefore, we must declare a NodeHandle, and then initialize, like so:

```cpp
int main(int argc, char **argv)
{
    // Initialize a ros node
    ros::init(argc, argv, "test_node");
    ros::NodeHandle nh;

    // Create an object of PelvisControlInterface - used for actually altering the height of the robot
    PelvisControlInterface pelvisInt(nh);
```
Now, once we have created the Interface object, we can change the height of the pelvis to 1.05 meters. The robot starts off at around 0.90 meters for pelvis height.

```cpp
    float height = 1.05;

    // change the pelvis height. This is a non-blocking call.
    pelvisInt.controlPelvisHeight(height);
```
Once all of that code is put together, the final program should like the following:

```cpp
#include <tough_controller_interface/pelvis_control_interface.h>

int main(int argc, char **argv)
{
    // Initialize a ros node
    ros::init(argc, argv, "test_node");
    ros::NodeHandle nh;

    // Create an object of PelvisControlInterface - used for actually altering the height of the robot
    PelvisControlInterface pelvisInt(nh);
    std::cout << pelvisInt.getPelvisHeight() << std::endl;
    float height = 1.05;

    // change the pelvis height. This is a non-blocking call.
    pelvisInt.controlPelvisHeight(height);

    // wait for the robot to move
    ros::Duration(2).sleep();
    ROS_INFO("Motion finished");
    return 0;
}
```

