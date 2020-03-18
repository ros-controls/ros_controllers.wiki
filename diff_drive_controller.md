## Differential Drive Controller

The `diff_drive_controller` package for a differential drive mobile base. See also the corresponding controller's [ROS wiki page](http://wiki.ros.org/diff_drive_controller) and the [C++ API documentation](http://docs.ros.org/melodic/api/diff_drive_controller/html/index.html).

### Overview

The controller works with a velocity twist (subscribes to `cmd_vel` of type [geometry_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)) from which it extracts the `x` component of the `linear` velocity and the `z` component of the `angular` velocity. Velocities on other components are ignored.

The data of the received velocity twist message is split and then sent on the two wheels of a differential drive wheel base using the [`hardware_interface::JointHandle::setCommand`](http://docs.ros.org/melodic/api/hardware_interface/html/c++/classhardware__interface_1_1JointHandle.html#a352fb0bfb003299f5da75963a1dfbfd6) method of the [`hardware_interface::VelocityJointInterface`](http://docs.ros.org/melodic/api/hardware_interface/html/c++/classhardware__interface_1_1VelocityJointInterface.html). Odometry is computed from the feedback from the hardware (also via [`hardware_interface::VelocityJointInterface`](http://docs.ros.org/melodic/api/hardware_interface/html/c++/classhardware__interface_1_1VelocityJointInterface.html) using pointers and not relying on ROS interfaces (e.g. topics, services, actions)), and published over the `odom` topic of type [nav_msgs/Odometry](http://docs.ros.org/api/nav_msgs/html/msg/Odometry.html). 

Note that [`hardware_interface::VelocityJointInterface`](http://docs.ros.org/melodic/api/hardware_interface/html/c++/classhardware__interface_1_1VelocityJointInterface.html) inherits from [`hardware_interface::JointCommandInterface`](http://docs.ros.org/melodic/api/hardware_interface/html/c++/classhardware__interface_1_1JointCommandInterface.html) which allows both reading joint state and commanding [effort|velocity|position]-based joints (see this [answer](https://answers.ros.org/question/209619/differences-between-hardware-interfaces/?answer=209636#post-id-209636)).
Joints that are read-only should use [`hardware_interface::JointStateInterface`](http://docs.ros.org/melodic/api/hardware_interface/html/c++/classhardware__interface_1_1JointStateInterface.html) (not used by `diff_drive_controller`) such as caster wheel joints that provide feedback from attached sensors.

### Requirements

As with all controllers of ROS control, a description of the robot is required as urdf/xacro.

### Setup for Gazebo

Refer to this [gazebo tutorial](http://gazebosim.org/tutorials?tut=ros_control). Although this tutorial is helpful you should be aware that it was written for gazebo version 1.9 and some parts are not up to date. 

### Setup using real Hardware

Requires you to write your own robot class inheriting from `hardware_interface::RobotHW` and implement the `read()` and `write()` methods. For an example see [ros_control_boilerplate](https://github.com/PickNikRobotics/ros_control_boilerplate).
The sensors would be the encoders and the actuators would (most likely) be velocity controlled motors.

There are generally two 'types' (no official distinctions, merely suggestions) of `hardware_interface` implementations (see [this answer](https://answers.ros.org/question/266162/how-to-utilise-diff_drive_controller-package-in-my-robot/?answer=266172#post-id-266172)):

- those that use ROS msgs to communicate with nodes that implement the actual interface to the hardware
- those that do not use ROS msgs, but some other means (direct register access, a UDP/TCP connection, etc)