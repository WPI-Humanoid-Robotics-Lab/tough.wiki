## This is the installation for Tough 0.11 on Ubuntu 1604 LTS with ROS Kinetic.
#### Before you follow these instructions, make sure you have first installed Tough 0.9 from these [instructions](https://github.com/WPI-Humanoid-Robotics-Lab/tough/wiki/Tough-0.9-and-part-of-0.11-Installation). If that is done, continue on.

We will need to navigate to the Tough API and checkout to a new branch.
```
cd ~/catkin_ws/src/tough/
git checkout kinetic-0.11
```

We had to run 

```
./gradlew --info
```

At one point to get the cache cleared and load properly.

# TO FINISH LATER
https://github.com/vcstools/vcstools







When you are moving to 0.11, do this:

sudo apt-get install python3-vcstools

rosdep update

run the vcstools atlas_ws_0.11.conf file right under the directory that is the catkin workspace.
you run it by running this command: rosdep install --from-paths src --ignore-src -r -y

This is the atlas_ws_0.11.conf file (Note that the spaces and tabs matter):

repositories:
 # Depends on:
   tough:
       type: git
       url: https://github.com/WPI-Humanoid-Robotics-Lab/tough.git
       version: kinetic-0.11.0
       
 #Depends on:
   ihmc_repos/ihmc_ros_core:
       type: git
       url: https://github.com/WPI-Humanoid-Robotics-Lab/ihmc_ros_core.git
       version: open-robotics-0.11.0-release
 #Depends on:
   ihmc_repos/ihmc_ros_control:
       type: git
       url: https://github.com/WPI-Humanoid-Robotics-Lab/ihmc-ros-control.git
       version: open-robotics-0.11.0-release
 #Depends on:
   ihmc_repos/ihmc_atlas_ros:
       type: git
       url: https://github.com/WPI-Humanoid-Robotics-Lab/ihmc_atlas_ros.git
       version: open-robotics-0.11.0-release
 
 #Depends on:
   ihmc_repos/ihmc_valkyrie_ros:
       type: git
       url: https://github.com/ihmcrobotics/ihmc_valkyrie_ros.git
       version: develop
       
 #Depends on:
   tough_moveit_configs:
       type: git
       url: https://github.com/WPI-Humanoid-Robotics-Lab/tough_moveit_configs.git
       version: master




Run 

rosdep update

again after getting all of these dependencies

Then, in nothre               terminal, ru nrrrrr

rosrun tough_gui tough_gui

This controls the robot


THis line below:

`roslaunch tough_perception_bringup field_laser_assembler.launch robot_name:=atlas`

THis brings up the robot in the tough_gui withou multisense






unset the 2 ros uri and hostname variables
source devel/setup.bash
