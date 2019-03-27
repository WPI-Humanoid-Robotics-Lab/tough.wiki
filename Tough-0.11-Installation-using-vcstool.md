# Tough installation using vcstool
## Dependencies
1. We first need to install some dependencies
```bash
sudo apt-get install ros-kinetic-controller-interface ros-kinetic-effort-controllers  ros-kinetic-footstep-planner ros-kinetic-humanoid-* ros-kinetic-multisense-* ros-kinetic-robot-self-filter ros-kinetic-trac-ik-* ros-kinetic-moveit-* ros-kinetic-moveit-ros-* ros-kinetic-laser-assembler ros-kinetic-fiducials
```
2. Install Java 8. [original source](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html)
```bash
sudo add-apt-repository ppa:webupd8team/java
sudo apt update
sudo apt install oracle-java8-installer oracle-java8-set-default
```
3. Now we check the installation:
```bash
javac -version

javac 1.8.0_181 # Output should be some version of java. It can be different than 1.8
 
```
4. Modify `~/.bashrc` file to include `JAVA_HOME` and `IHMC_SOURCE_LOCATION` variable. Add these to the end of your `~/.bashrc`. We will download ihmc source in following steps.
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-oracle
export IHMC_SOURCE_LOCATION=~/repository-group/ihmc-open-robotics-software
```
5. Install fiducials pach
>Notice the folder `~/repository-group`. This is going to hold all of the IHMC repos. The WPI repos will go in the catkin workspace `~/catkin_ws`.
5. Download IHMC Open robotics software. It is preferable to use the paths as given here. If this path changes, ~/.bashrc needs to be updated as well.
```bash
# We start in the user's home directory.
cd && git clone https://github.com/ihmcrobotics/repository-group.git 
cd repository-group && git checkout 0.11.0
git clone https://github.com/WPI-Humanoid-Robotics-Lab/ihmc-open-robotics-software --branch 0.11.0-warner --single-branch
```

## Installing TOUGH 0.11
1. Install vcstool and catkin_tools if not already installed. Instructions are available [here](https://github.com/WPI-Humanoid-Robotics-Lab/atlas_workspace). Once vcstool is available run the following commands to download required repositories.

```bash
# skip next 2 lines if you already have a catkin workspace created
mkdir ~/catkin_ws && cd ~/catkin_ws 
catkin config --init --mkdirs  
# Navigate to src directory of catkin workspace 
cd src  
# download vcs config file
wget https://github.com/WPI-Humanoid-Robotics-Lab/atlas_workspace/raw/master/atlas_ws_0.11.yaml
vcs import < atlas_ws_0.11.yaml  
cd .. && catkin_make
```
2. Source the ros packages, this can be added to ~/.bashrc

```bash
source devel/setup.bash
```
3. We can start the simulation that compiles everything when it runs for the first time. It will take about 10-15 minutes in the run. Later runs would be faster 
```bash
roslaunch ihmc_atlas_ros ihmc_atlas_scs_demo01.launch use_local_build:=true
```
