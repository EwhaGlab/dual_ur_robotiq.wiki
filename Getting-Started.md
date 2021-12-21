## Testing environment
Unbuntu 18.04 with ROS melodic, RT kernel version 5.2.21  
[Other implementation details](https://github.com/yaesolKim/dual_ur_robotiq/wiki/Implementation-detail)

## Prerequisites

1. Install Ubuntu and install real-time kernel.   
2. Install ROS following instructions provided [here](http://wiki.ros.org/Installation/Ubuntu).    
5. Install moveit following instructions provided [here](https://moveit.ros.org/install).   

## Build and Compile
1. Create a catkin workspace and clone this repository
```
# source global ros
$ source /opt/ros/<your_ros_version>/setup.bash

$ mkdir -p robot_ws/src && cd robot_ws/src
$ git clone https://github.com/yaesolKim/robotiq.git src/robotiq
$ git clone https://github.com/yaesolKim/dual_ur_robotiq.git src/dual_ur_robotiq
$ git clone https://github.com/yaesolKim/Universal_Robots_ROS_Driver.git src/Universal_Robots_ROS_Driver

# optional
$ git clone https://github.com/ros-controls/ros_controllers.git src/ros_controllers
```

2. Install the dependencies
```
$ sudo apt update -qq
$ rosdep update
$ rosdep install --from-paths src --ignore-src -y
```

3. Build the workspace
```
$ catkin_make
```

4. Activate the workspace (ie: source it)
```
$ source devel/setup.bash
```



## Enables UR5e robot remote control
I tried to follow the UR ROS package description ([here](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver)), but robot PC keep shows "external control connection refused". Instead of using this method, I followed the method [here](https://www.clearpathrobotics.com/assets/guides/melodic/ur/ur_e_setup/ros.html).  

## Network Setup   

1. [Router Setup](https://github.com/yaesolKim/dual_arm/wiki/Network-Router-Setup)   
2. [ROS_MASTER PC Setup](https://github.com/yaesolKim/dual_arm/wiki/PC-Network-Setup)   
3. [UR5e Setup](https://github.com/yaesolKim/dual_arm/wiki/UR5e-Network-Setup)


### IP address:
left arm: 192.168.1.21   
right arm: 192.168.1.22   

left finger: 192.168.1.11   
right finger: 192.168.1.12   



