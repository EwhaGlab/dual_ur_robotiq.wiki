## Testing environment
Unbuntu 18.04 with ROS melodic, RT kernel version 5.2.21  
[Other implementation details](https://github.com/yaesolKim/dual_ur_robotiq/wiki/Implementation-detail)

## Prerequisites

1. Install Ubuntu and install real-time kernel.   
2. Install ROS following instructions provided [here](http://wiki.ros.org/Installation/Ubuntu).  
3. Install Universal_Robots_ROS_Driver following instructions [here](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver).  
4. Install robotiq ros driver following instructions provided(https://github.com/ros-industrial/robotiq).   
5. Install moveit   

## Build and Compile
1. Create a catkin workspace and clone this repository
```
$ mkdir robot_ws && cd robot_ws && mkdir src
$ catkin_init_workspace
$ cd src
$ git clone https://github.com/ros-industrial/robotiq.git
$ git clone https://github.com/ros-controls/ros_controllers.git
$ git clone https://github.com/yaesolKim/dual_ur_robotiq.git
```

2. Install the dependencies
```
$ cd ..
$ rosdep update
$ rosdep install --from-paths src/ --ignore-src --rosdistro melodic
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



