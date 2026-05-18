# ROS2 Two Arm Robot

A dual-arm robot project developed with ROS 2 Jazzy.

## Features

- Dual-arm robot description (URDF/Xacro)
- ROS 2 Jazzy
- MoveIt2 motion planning
- ros2_control integration
- Gazebo simulation
- Joint trajectory control
- RViz visualization

## Project Structure

```text
src/
├── my_robot_description/
├── my_robot_bringup/
├── my_robot_moveit_config/
├── my_robot_interfaces/
└── my_robot_commander_py/



cd ~/ros2_ws_twoarmrobot
colcon build
source install/setup.bash


ros2 launch my_robot_bringup my_robot.launch.xml
