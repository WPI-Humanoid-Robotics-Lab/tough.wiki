These are the instructions for installing Tough on a laptop with Ubuntu 1604 LTS and ROS 1 Kinetic.

First, we need to do a bunch of apt-get installations.

```
sudo apt-get install ros-kinetic-controller-interface
sudo apt-get install ros-kinetic-effort-controllers 
sudo apt-get install ros-kinetic-footstep-planner 
sudo apt-get install ros-kinetic-humanoid-*
sudo apt-get install ros-kinetic-multisense-*
sudo apt-get install ros-kinetic-robot-self-filter 
sudo apt-get install ros-kinetic-trac-ik-*
sudo apt-get install ros-kinetic-moveit-*
sudo apt-get install ros-kinetic-moveit-ros-*
sudo apt-get install ros-kinetic-laser-assembler

```

Or you could just do this:

```
sudo apt-get install ros-kinetic-controller-interface && sudo apt-get install ros-kinetic-effort-controllers && sudo apt-get install ros-kinetic-footstep-planner && sudo apt-get install ros-kinetic-humanoid-* && sudo apt-get install ros-kinetic-multisense-* && sudo apt-get install ros-kinetic-robot-self-filter && sudo apt-get install ros-kinetic-trac-ik-* && sudo apt-get install ros-kinetic-moveit-* && sudo apt-get install ros-kinetic-moveit-ros-* && sudo apt-get install ros-kinetic-laser-assembler
```

```
# We start in the user's home directory.
cd && git clone https://github.com/WPI-Humanoid-Robotics-Lab/ihmc-open-robotics-software && cd ihmc-open-robotics-software/ && git checkout 0-9-support-16.04
```
