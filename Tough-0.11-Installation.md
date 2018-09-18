## This is the installation for Tough 0.11 on Ubuntu 1604 LTS with ROS Kinetic.
# Tough 0.11 installation

Similar to the installation of 0.9, we are assuming that the catkin workspace catkin_ws/is located under the home directory ~/.

## If the TOUGH 0.9 is already installed, then directly jump to [upgrade section](#upgrading)

First, we need to do a bunch of apt-get installations.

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
## Install and configure Java
Now we need to make sure we have Java 8 installed.
You can follow these links:
[tipsonubuntu](http://tipsonubuntu.com/2016/07/31/install-oracle-java-8-9-ubuntu-16-04-linux-mint-18/)
[webupd8](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html)
Or you can follow these steps:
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
```
javac 1.8.0_181
```
Then we set environment variables and the default java version.
```bash
sudo apt install oracle-java8-set-default
```  
Now we start **editing the `~/.bashrc` file**.
We need to make sure that the `~/.bashrc` has the `JAVA_HOME` variable set as well as the `IHMC_SOURCE_LOCATION` variable. Add these to the end of your `~/.bashrc`

```bash
export JAVA_HOME=/usr/lib/jvm/java-8-oracle
export IHMC_SOURCE_LOCATION=~/repository-group/ihmc-open-robotics-software
```
Notice the folder `~/repository-group`. This is going to hold all of the IHMC repos. The WPI repos will go in the catkin workspace `~/catkin_ws`. We are separating the organization dependencies because things will go south if we don't.
Start with these commands:
- We start in the user's home directory.
```bash
cd && git clone https://github.com/ihmcrobotics/repository-group.git
cd repository-group
git clone https://github.com/WPI-Humanoid-Robotics-Lab/ihmc-open-robotics-software && cd ihmc-open-robotics-software/ && git checkout 0-9-support-16.04
```

Now we start installing repositories in our catkin workspace.
Moving on to the Tough library dependencies.
```bash
cd ~/catkin_ws/src
mkdir ihmc_repos && cd ihmc_repos # The repos come from IHMC, but WPI hosts their own forks, so we name it by the source
git clone  https://github.com/WPI-Humanoid-Robotics-Lab/ihmc-ros-control.git && cd ihmc-ros-control && git checkout 0.11.0-warner
cd ..
git clone  https://github.com/WPI-Humanoid-Robotics-Lab/ihmc_atlas_ros.git && cd ihmc_atlas_ros/ && git checkout 0.11.0-warner
cd ..
git clone https://github.com/WPI-Humanoid-Robotics-Lab/ihmc_ros_core.git && cd ihmc_ros_core && git checkout 0.11.0-warner
cd ~/catkin_ws/
```
  
## Download atlas_workspace
To download and work with the atlas_workspace navigate to the desired folder where you want to keep atlas_workspace (in the current example, the files are kept at home folder), and download the atlas_workspace. This will contain all the .yaml files required.
```bash
cd #This path is for the example only. Change if required.
git clone https://github.com/WPI-Humanoid-Robotics-Lab/atlas_workspace.git
```

As the needed files are placed in the directory, proceed with the configuration files to quickly pull down Atlas repositories using vcstool for various workstations.  

## Install vcstool  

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

## Install catkin_tools  
  
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'  
wget http://packages.ros.org/ros.key -O - | sudo apt-key add -  
sudo apt-get update  
sudo apt-get install python-catkin-tools  
```  

## Instructions for workspace:  

Navigate to the workspace ( cd ~/workspace )  
**Do not paste the commands as it is.** Please enter the path to yaml where you've kept the files. As the home directory was referred previously, we're considering the same here.
```bash
catkin config --init --mkdirs  
cd src  
sudo vcs import < ~/atlas_workspace/repos.yaml  
```
  
  
# Upgrading
#### Before you follow these instructions, make sure you have first installed Tough 0.9 from these [instructions](https://github.com/WPI-Humanoid-Robotics-Lab/tough/wiki/Tough-0.9-and-part-of-0.11-Installation), or previously had Tough 0.9. If that is done, continue on.

### Do not continue if 0.11 installation is already done from the above instructions.

We will need to navigate to the Tough API and checkout to a new branch.
```bash
cd ~/catkin_ws/src/tough/
git checkout kinetic-0.11
```

We had to run 

```bash
./gradlew --info
```

At one point to get the cache cleared and load properly.

## TO FINISH LATER
https://github.com/vcstools/vcstools

When you are moving to 0.11, do this:
```bash
sudo apt-get install python3-vcstools
rosdep update
```

run the vcstools atlas_ws_0.11.conf file right under the directory that is the catkin workspace.
you run it by running this command: 
```bash
rosdep install --from-paths src --ignore-src -r -y
```

This is the atlas_ws_0.11.conf file (Note that the spaces and tabs matter):
```yaml
repositories:
 ## Depends on:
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
```



Run 
```bash
rosdep update
```

again after getting all of these dependencies
in another terminal, run gui:
```bash
rosrun tough_gui tough_gui
```

run the perception nodes:

```bash
roslaunch tough_perception_bringup field_laser_assembler.launch robot_name:=atlas
```

This brings up the robot in the tough_gui without multisense

unset the 2 ros uri and hostname variables
```bash
source devel/setup.bash
```