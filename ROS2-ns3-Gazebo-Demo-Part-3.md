Here in Part 3 we use a Gazebo plugin that updates the antenna position in ns-3 directly rather than having a ROS2 Node listen to Gazebo telemetry messages and update the antenna position in ns-3.

The approach of starting a talker and listener and moving the diff drive robot will be the same but the ns-3 program will be quite different.  We will use `diff_drive_ns3_gazebo` instead of `diff_drive_ns3_ros2`.

# Setup
Setup for part 2 includes the following installation:

* Gazebo 9.
* A ns-3 Wifi Emulator program modified to interact with a Gazebo plugin to change the antenna position.
* Setting additional Global variables.

As with Part 2, once setup is complete we run the talker-listener demo over the Wifi emulator while manipulating the antenna position of the talker by issuing ROS2 Twist commands to the differential drive robot being modeled in Gazebo.

# Install Gazebo
Install Gazebo 9 per http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install:

    curl -sSL http://get.gazebosim.org | sh

Maybe type `sudo apt update; sudo apt upgrade` then retry if this fails.

Open Gazebo to verify that it comes up:

    gazebo

We will be interfacing with Gazebo directly using a World plugin.  Gazebo will not be interfacing with ROS2.  Regardless, install `ros-crystal-gazebo-ros-pkgs` in order to get the diff drive model plugin `libgazebo_ros_diff_drive.so`:

    sudo apt install ros-crystal-gazebo-ros-pkgs

# Build the `diff_drive_ns3_gazebo` Program
The `diff_drive_ns3_gazebo` program has two parts:

* The ns-3 part that runs the network simulator which passes Wifi traffic between network namespaces.
* The Gazebo World plugin part that reads the diff drive `vehicle` model's pose and writes it into the ns-3 antenna location associated with network namespace `nns1`.

Because both the ns-3 part blocks, it is run from a thread.  When exiting the `diff_drive_ns3_ros2` program, you will need to press Ctrl-C twice to exit both parts.

ns-3 programs are natively built and run using the WAF build tool.  Gazebo plugins are natively built using the CMake build tool.  We chose to build the `diff_drive_ns3_gazebo` program using CMake.  As a result, we must define global variables so that our program can find the ns-3 components that were installed in [[ROS2 ns3 Gazebo Demo Part 1]].  Please add this to your `.initrc` file so that the ns-3 parts of `diff_drive_ns3_ros2` can build and so that the ns-3 parts of `diff_drive_ns3_ros2` can run:

    # ns-3 compatibility
    export LD_LIBRARY_PATH=~/repos/ns-3-allinone/ns-3.29/build/lib:$LD_LIBRARY_PATH
    export PATH=$HOME/repos/ns-3-allinone/ns-3.29/build/src/fd-net-device:$HOME/repos/ns-3-allinone/ns-3.29/build/src/tap-bridge:$PATH

Start a new terminal so these ns-3 compatibility global variables are present in your command shell.

Now Build the `diff_drive_ns3_gazebo` program:

    cd ~/gits/ns3_gazebo/ns3_gazebo_plugin
    mkdir build
    cmake ../
    make

# About the Customm Diff Drive World
The `gazebo_ros_diff_drive_ns3_gazebo.world` is identical to `gazebo_ros_diff_drive_demo.world` packaged with `ros-crystal-gazebo-ros-pkgs` except that it has been modified to additionally load our world plugin, `diff_drive_ns3_gazebo_world`.  When Gazebo starts with this world, it will start ns-3.

# Start Gazebo
Start Gazebo with the diff drive demo world:

    cd ~/gits/ns3_gazebo/ns3_gazebo_plugin
    gazebo --verbose gazebo_ros_diff_drive_ns3_gazebo.world

Sometimes Gazebo doesn't start because a previous run has not fully shut down.  Try `killall gzserver`.

If you like, you may prefer to start the diff drive demo world without the GUI:

    cd ~/gits/ns3_gazebo/ns3_gazebo_plugin
    gzserver --verbose gazebo_ros_diff_drive_ns3_gazebo.world

# Start the Talker Listener Demo
Start the Talker Listener Demo, if not still running from Part 1:

Open a window and start a bash process that uses network namespace `nns1`:

    sudo ip netns exec nns1 /bin/bash

and start a talker

    ros2 run demo_nodes_cpp talker

Open a window for another network namespace:

    sudo ip netns exec nns2 /bin/bash

and start a listener

    ros2 run demo_nodes_cpp listener

# Move the diff drive robot
Move the diff drive robot to move the antenna.

* The antenna starting location of `nns1` is x=0,y=0,z=0.
* The antenna location of `nns2` is x=5,y=0,z=0.
* Moving the diff_drive robot moves the antenna location of `nns1`.
* The listener in the talker/listener demo will begin to fail at about 25 meters separation.

Open a command window from which to publish Twist messages in order to move the diff_drive robot.

Move positive x continuous:

    ros2 topic pub /demo/cmd_demo geometry_msgs/Twist '{linear: {x: 1.0}}' -1

Move negative x continuous:

    ros2 topic pub /demo/cmd_demo geometry_msgs/Twist '{linear: {x: -1.0}}' -1

Note: these publish operations are not always received by the Gazebo Physics engine.  You may need to repeat them to make them take hold.  You may observe the x location in the window running `diff_drive_ns3_ros2`.

