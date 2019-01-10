# Controller Interface example

## Using GripperControlInterface
GripperControlInterface is a library to control different grippers supported by IHMC controllers. This example is tested on Robotiq hands on ATLAS robot.

![robotiq_gripper](https://assets.robotiq.com/production/products/header_mobile_image/da430b5116dc87d6ad46e768ffee30f4bc05a432dac3c7c3cb70212beb5976c2.jpg)


[![Youtube video](https://img.youtube.com/vi/SOAgbEdCb3I&t=7s/0.jpg)](https://www.youtube.com/watch?v=SOAgbEdCb3I&t=7s)


## Source code
```cpp
#include <tough_controller_interface/gripper_control_interface.h>
#include <stdlib.h>
#include <std_msgs/String.h>
#include <tough_common/tough_common_names.h>


void demo_gripper(GripperControlInterface &gripcont)
{
    std::vector<GripperControlInterface::GRIPPER_MODES> gripperModes{
                    GripperControlInterface::BASIC,
                    GripperControlInterface::PINCH,
                    GripperControlInterface::WIDE,
                    GripperControlInterface::SCISSOR,
                    GripperControlInterface::HOOK};

    std::vector<RobotSide> gripperSide{RobotSide::LEFT, RobotSide::RIGHT};
    for(auto side:gripperSide)
    {
        ROS_INFO("[SIDE] %s",(side==RobotSide::LEFT) ? "Left" : "Right");

        for(auto mode:gripperModes)
        {
            ROS_INFO_STREAM("[mode] " << gripcont.getModeName(mode));

            gripcont.setMode(side,mode);

            ros::Duration(2).sleep();

            ROS_INFO("\t closing gripper");
            gripcont.closeGripper(side);

            ros::Duration(2).sleep();

            ROS_INFO("\t opening gripper");
            gripcont.openGripper(side);

            ros::Duration(2).sleep();

            ROS_INFO("\t closing Fingers");
            gripcont.closeFingers(side);

            ros::Duration(2).sleep();

            ROS_INFO("\t opening Fingers");
            gripcont.openFingers(side);

            ros::Duration(2).sleep();

            ROS_INFO("\t closing Thumb");
            gripcont.closeThumb(side);

            ros::Duration(2).sleep();

            ROS_INFO("\t opening Thumb");
            gripcont.openThumb(side);

            ros::Duration(2).sleep();
        }
        ros::Duration(2).sleep();
        ROS_INFO("Resetting gripper");
    //    gripcont.resetGripper(RobotSide::LEFT);
    //    ros::Duration(8).sleep();
        gripcont.setMode(side,GripperControlInterface::BASIC);
        gripcont.closeGripper(side);
    }

}


int main(int argc, char **argv){

    ros::init(argc, argv, "test_gripper_control");
    ros::NodeHandle nh;
    GripperControlInterface gripcont(nh);
    std::cout << argc << std::endl;



    // wait a reasonable amount of time for the subscriber to connect
    ros::Time wait_until = ros::Time::now() + ros::Duration(0.5);
    while (ros::Time::now() < wait_until)
    {
        ros::WallDuration(0.1).sleep();
    }


    std::vector<double> leftGrip,rightGrip;
    if(argc == 2 )
    {
        if (argv[1][0] == '1')
        {
            ROS_INFO("opening both grippers");
            gripcont.openGripper(LEFT);
            gripcont.openGripper(RIGHT);
        }
        else
        {
            ROS_INFO("closing both grippers");
            gripcont.closeGripper(LEFT);
            gripcont.closeGripper(RIGHT);
        }

    }
    else if(argc == 3)
    {
        RobotSide side = (RobotSide)std::atoi(argv[1]);
        int state = std::atoi(argv[2]);

        std::string side_str = side == RobotSide::LEFT ? "left" : "right";

        ROS_INFO_STREAM("moving " << side_str << " gripper to " << argv[2]);
        gripcont.controlGripper(side, state);
    }
    else
    {
        ROS_INFO("Usage: rosrun <node_name> 1 \n to open grippers \n running demo");
        demo_gripper(gripcont);

    }
    ros::spinOnce();
    ros::Duration(2).sleep();

    ROS_INFO("motion complete");
    return 0;
}
```

## walkthrough
create a ROS node handler and initialize an object of `GripperControlInterface` with it.  
```cpp
    ros::init(argc, argv, "test_gripper_control");
    ros::NodeHandle nh;
    GripperControlInterface gripcont(nh);
```
Gripper can perform various actions such as `open gripper`,`close gripper`, `open finger`,`close finger`,`open thumb`,`close thumb. the API calls are as follows: 

 - open gripper  
```cpp
    gripcont.openGripper(side); // side can be: LEFT or RIGHT
```
 - close gripper
```cpp
   gripcont.closeGripper(side);
```
 - open finger  
```cpp
    gripcont.openFingers(side); 
```
 - close finger
```cpp
   gripcont.closeFingers(side);
```
 - open thumb  
```cpp
    gripcont.openThumb(side); 
```
 - close thumb
```cpp
   gripcont.closeThumb(side);
```
The gripper module has multiple modes and needs to be set before executing any gripper action.
- BASIC
- PINCH
- WIDE
- SCISSOR
- HOOK

The function `demo_gripper` iterates over all the gripper modes and actions

```cpp
// vector of gripper modes to be iterated
std::vector<GripperControlInterface::GRIPPER_MODES> gripperModes{
                    GripperControlInterface::BASIC,
                    GripperControlInterface::PINCH,
                    GripperControlInterface::WIDE,
                    GripperControlInterface::SCISSOR,
                    GripperControlInterface::HOOK};

// vector of robot sides
std::vector<RobotSide> gripperSide{RobotSide::LEFT, RobotSide::RIGHT};
```
Setting the gripper mode is similar to any action by calling the setter 'setMode'. Sides can have different modes at the same time.

```cpp
gripcont.setMode(side,mode);
```

To reset and calibrate the gripper 'gripcont.resetGripper(RobotSide side);' can be invoked.
