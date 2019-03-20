Here in part 2 we install Gazebo and then run the Differential Drive demo.  Part 2 is based on http://gazebosim.org/tutorials?tut=ros2_installing&cat=connect_ros but includes robot control that runs through the ns-3 Wifi network simulator.

# Install Gazebo
Install Gazebo 9 per http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install:

    curl -sSL http://get.gazebosim.org | sh

Open Gazebo to verify that it comes up:

    gazebo

Gazebo does not interface with ROS directly.  Install packages so ROS2 Crystal can interface with Gazebo9:

    sudo apt install ros-crystal-gazebo-ros-pkgs

These packages include several demo worlds.  We will use https://github.com/ros-simulation/gazebo_ros_pkgs/blob/ros2/gazebo_plugins/worlds/gazebo_ros_diff_drive_demo.world, which uses `libgazebo_ros_diff_drive.so` from https://github.com/ros-simulation/gazebo_ros_pkgs/blob/ros2/gazebo_plugins/src/gazebo_ros_diff_drive.cpp.

Add core tools:

    sudo apt install ros-crystal-ros-core

Start Gazebo with the Differential Drive demo:

    gazebo --verbose /opt/ros/crystal/share/gazebo_plugins/worlds/gazebo_ros_diff_drive_demo.world

Here are some commands taken from `gazebo_ros_diff_drive_demo.world`:

    Gazebo ROS differential drive plugin demo
    Try sending commands:
      ros2 topic pub /demo/cmd_demo geometry_msgs/Twist '{linear: {x: 1.0}}' -1
      ros2 topic pub /demo/cmd_demo geometry_msgs/Twist '{angular: {z: 0.1}}' -1
    Try listening to odometry:
      ros2 topic echo /demo/odom_demo
    Try listening to TF:
      ros2 run tf2_ros tf2_echo odom chassis
      ros2 run tf2_ros tf2_echo chassis right_wheel
      ros2 run tf2_ros tf2_echo chassis left_wheel

Try one at a command prompt to see that something happens:

    ros2 topic pub /demo/cmd_demo geometry_msgs/Twist '{linear: {x: 1.0}}' -1

# Install `diff_drive` packages

* Install this repository:

      mkdir ~/gits
      cd ~/gits
      git clone https://github.com/nps-ros2/ns3_gazebo.git

* Build the differential drive robot as a ROS2 package.  This package will contain a ROS2 node that will listen to telemetry information from Gazebo `diff_drive` physics robot.

      cd ~/gits/ns3_gazebo/diff_drive_robot
      colcon build
      source install/local_setup.bash

* Build `diff_drive_main`.  This is under development and will change.

      cd ~/gits/ns3_gazebo/diff_drive_main
      colcon build

# Start the `diff_drive` demo

* Start Gazebo with the Differential Drive demo:

      gazebo --verbose /opt/ros/crystal/share/gazebo_plugins/worlds/gazebo_ros_diff_drive_demo.world

* Start `diff_drive_main`
* Source and then start `diff_drive_main`.  This is under development and will change.

      cd ~/gits/ns3_gazebo/diff_drive_main
      source install/setup.bash
      ros2 run diff_drive_main diff_drive_main
