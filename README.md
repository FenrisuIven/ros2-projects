# ROS 2 Robotics Projects

**A series of ROS 2 robotics projects, each harder than the last: camera line following, lidar navigation, SLAM and autonomous drones. They are being built in C++ and tested in Gazebo simulation.**

![ROS 2](https://img.shields.io/badge/ROS_2_Jazzy-22314E?logo=ros&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo_Harmonic-F58113)
![Ubuntu](https://img.shields.io/badge/Ubuntu_24.04-E95420?logo=ubuntu&logoColor=white)

**What the series covers:** robot modelling (URDF/Xacro, TF), physics simulation, computer vision (OpenCV), control theory (PID), SLAM and Nav2 navigation, PX4 drone autopilot.

## Projects

| # | Project | Status |
|---|---------|--------|
| 1 | [Line follower](#p1-line-follower) | 🚧 In progress |
| 2 | Lidar patrol robot | Planned |
| 3 | Warehouse rover (SLAM + Nav2) | Planned |
| 4 | Custom navigation controller | Planned |
| 5 | Autonomous drone (PX4) | Planned |
| 6 | Vision-based drone landing | Planned |

## Environment

- ROS2 Jazzy, Ubuntu 24.04 (WSL2)
- Gazebo Harmonic
- C++ (rclcpp)

## Build

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

## Details

### P1: Line follower

A differential-drive robot that follows a line on the floor using only a camera, simulated in Gazebo.

The robot is described in URDF/Xacro: two rear drive wheels, a front caster and a downward-tilted camera. Its dimensions are fully parameterized, so the camera, wheels and caster stay aligned when you change the body size. A C++ vision node uses OpenCV to find the line in the camera image and measure how far the robot has drifted from it. A PID controller node turns that error into wheel velocity commands to steer the robot back onto the line.

**What it covers:** URDF/Xacro and TF frames, Gazebo simulation and the ROS–Gazebo bridge, image processing with OpenCV and cv_bridge, PID control, launch files and parameters.

**Status:**
- [x] Robot model (URDF/Xacro)
- [x] Visualization in RViz
- [ ] Gazebo simulation with drive plugin and camera
- [ ] Line track world
- [ ] Vision node (line detection)
- [ ] PID controller node
- [ ] Demo GIF

## Author

**[Alona Mostova](https://github.com/FenrisuIven)**, Full-Stack Web Developer
[linkedin.com/in/alona-mostova](https://linkedin.com/in/alona-mostova)
