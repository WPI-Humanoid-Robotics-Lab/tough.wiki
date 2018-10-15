We are assuming that the catkin workspace `catkin_ws/`is located under the home directory `~/`.

We first need to install some dependencies

```bash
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

```bash
sudo apt-get install ros-kinetic-controller-interface && sudo apt-get install ros-kinetic-effort-controllers && sudo apt-get install ros-kinetic-footstep-planner && sudo apt-get install ros-kinetic-humanoid-* && sudo apt-get install ros-kinetic-multisense-* && sudo apt-get install ros-kinetic-robot-self-filter && sudo apt-get install ros-kinetic-trac-ik-* && sudo apt-get install ros-kinetic-moveit-* && sudo apt-get install ros-kinetic-moveit-ros-* && sudo apt-get install ros-kinetic-laser-assembler
```

Now we need to make sure we have Java 8 installed.
You can follow these links:
[tipsonubuntu](http://tipsonubuntu.com/2016/07/31/install-oracle-java-8-9-ubuntu-16-04-linux-mint-18/)
[webupd8](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html)
Or you can do these steps:
```bash
sudo add-apt-repository ppa:webupd8team/java
sudo apt update
sudo apt install oracle-java8-installer
```
Now we check the installation:
```bash
javac -version
```
You should get something like this:
```bash
javac 1.8.0_181
```
Then we set environment variables and the default java version.
```bash
sudo apt install oracle-java8-set-default
```
Now we start editing the `~/.bashrc` file.
We need to make sure that the `~/.bashrc` has the `JAVA_HOME` variable set as well as the `IHMC_SOURCE_LOCATION` variable. Add these to the end of your `~/.bashrc`
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-oracle
export IHMC_SOURCE_LOCATION=~/repository-group/ihmc-open-robotics-software
```
Notice the folder `~/repository-group`. This is going to hold all of the IHMC repos. The WPI repos will go in the catkin workspace `~/catkin_ws`. We are separating the organization dependencies because things will go south if we don't.
Start with these commands:
```bash
# We start in the user's home directory.
cd && git clone https://github.com/ihmcrobotics/repository-group.git
cd repository-group
git clone https://github.com/WPI-Humanoid-Robotics-Lab/ihmc-open-robotics-software && cd ihmc-open-robotics-software/ && git checkout 0.11.0-warner
```

## Installing TOUGH 0.11
### First we clone the atlas workspace repository in the home directory

```bash
cd && git clone https://github.com/WPI-Humanoid-Robotics-Lab/atlas_workspace.git
```

### Then we need to install vcstool

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'  
sudo apt-key adv --keyserver hkp://pool.sks-keyservers.net --recv-key 0xB01FA116  
sudo apt-get update  
sudo apt-get install python3-vcstool  
```
For autocomplete with vcstool, append this to the ~/.bashrc file:  
```bash
source /usr/share/vcstool-completion/vcs.bash  
```

### Install catkin_tools

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'  
wget http://packages.ros.org/ros.key -O - | sudo apt-key add -  
sudo apt-get update  
sudo apt-get install python-catkin-tools  
```

## Instructions for workspace:  

These instructions will clone all the repositories to the right place and checkout the correct branches. 
```bash
cd ~/catkin_ws
catkin config --init --mkdirs  
cd src  
sudo vcs import < ~/atlas_workspace/atlas_ws_0.11.yaml  
```

Then we need to change ownership of the packages to user
```bash
cd ~/catkin_ws
sudo chown -R username:username src/   # Enter your username
```

Now we source and make the workspace

```bash
source ~/.bashrc
source devel/setup.bash

cd ~/catkin_ws
catkin_make
```

We can start the rosnode that compiles everything.
```bash
roslaunch ihmc_atlas_ros ihmc_atlas_scs_demo01.launch use_local_build:=true
```

You can see the simulation environment with atlas robot.