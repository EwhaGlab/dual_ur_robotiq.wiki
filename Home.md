This wiki aims to give the information needed to use the dual arm ros package for the UR5e and robotiq finger.   


## Build and Compile
1. Clone this repository
```
mkdir robot_ws && cd robot_ws && mkdir src
catkin_init_workspace
cd src
git clone https://github.com/yaesolKim/dual_ur_robotiq.git
```

2. Install the dependencies
```
cd ..
rosdep install --from-paths src --ignore-src -r -y
```

3. Build the workspace
```
catkin_make
```





## Documentation
[Getting Started](#1-Getting-Started)
1. [Getting Started](https://github.com/yaesolKim/dual_arm/wiki/Getting-Started)  
2. [Control Single Arm](https://github.com/yaesolKim/dual_arm/wiki/Single-Arm-Control)  
3. [Control Dual arm](https://github.com/yaesolKim/dual_arm/wiki/Dual-Arm-Control)  

### Getting Started

urdf file: ~/dual_arm_description/urdf/dual_ur5e_robot.urdf.xacro     
