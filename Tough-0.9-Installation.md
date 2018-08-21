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

Now we need to make sure we have Java 8 installed.
You can follow these links:
[tipsonubuntu](http://tipsonubuntu.com/2016/07/31/install-oracle-java-8-9-ubuntu-16-04-linux-mint-18/)
[webupd8](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html)
Or you can do these steps:
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt update
sudo apt install oracle-java8-installer
```
Now we check the installation:
```
javac -version
```
Then we set environment variables.
```
sudo apt install oracle-java8-set-default
```
Now we start editing the ~/.bashrc file.
First, we need to ...

```
# We start in the user's home directory.
cd && git clone https://github.com/WPI-Humanoid-Robotics-Lab/ihmc-open-robotics-software && cd ihmc-open-robotics-software/ && git checkout 0-9-support-16.04
```
