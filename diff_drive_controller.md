## Differential Drive Controller

The `diff_drive_controller` package for a differential drive mobile base. See also the corresponding controller's [ROS wiki page](http://wiki.ros.org/diff_drive_controller) and the [C++ API documentation](http://docs.ros.org/melodic/api/diff_drive_controller/html/index.html).

The controller works with a velocity twist (subscribes to `cmd_vel` of type [geometry_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)) from which it extracts the `x` component of the `linear` velocity and the `z` component of the `angular` velocity. Velocities on other components are ignored.

The data of the received velocity twist message is split then sent on the two wheels of a differential drive wheel base. Odometry is computed from the feedback from the hardware (via [`hardware_interface::VelocityJointInterface`](http://docs.ros.org/melodic/api/hardware_interface/html/c++/classhardware__interface_1_1VelocityJointInterface.html) using pointers and no ROS interfaces (e.g. topics, services, actions)), and published over the `odom` topic of type [nav_msgs/Odometry](http://docs.ros.org/api/nav_msgs/html/msg/Odometry.html).