In order to work with the real robot setup, please use `sim-devel` branch. 

## Simulated Robot Execution

### 1. Run Gazebo
```commandline
roslaunch robot_gazebo dual_ur_robotiq.launch world:=table_box
```
### 2. Run Moveit! and Rviz
```commandline
roslaunch robot_moveit_config robot_moveit_planning_execution.launch sim:=true
roslaunch robot_moveit_config moveit_rviz.launch 
```

## Demo

### Pick and place simulation
```commandline
rosrun bimanual_manipulation pick_place_collision
```