We use lessons learned from the ROS2 ns3 Gazebo Demos 1-3 to build this demo.

Here we demonstrate defining an ad-hoc Wifi communication using a CSV file and testing network flows using ns-3 and a test launcher script.

# Setup

Setup for this demo includes the following installation:

* The ROS2 environment, see https://github.com/nps-ros2/ns3_gazebo/wiki/Installing-the-ROS2-Environment
* The ns-3 (ns-3.29) Network Simulator, see https://github.com/nps-ros2/ns3_gazebo/wiki/Installing-ns-3
* Setup for Network Namespaces and network devices, see https://github.com/nps-ros2/ns3_gazebo/wiki/Installing-Network-Namespaces-and-Network-Topology
* Building the ns3 program and the ROS2 nodes
* Setting up global variables
* Defining your robot scenario

Once setup is complete we run the talker-listener demo between separate network namespaces and between Gazebo and the host.

# Install the ROS2 environment
Install the ROS2 environment, see https://github.com/nps-ros2/nps-ros2-examples/wiki/Installing-the-ROS2-Environment

# Install ns-3
Install the ns-3 network simulator, see https://github.com/nps-ros2/ns3_gazebo/wiki/Installing-ns-3.

# Install Network Namespaces and Network Topology
Install network namespaces and their network devices as described at https://github.com/nps-ros2/ns3_gazebo/wiki/Installing-Network-Namespaces-and-Network-Topology.  In this example, use `--count 20` to support 1 Ground Station and 29 Robots.  Specifically:

    cd ~/gits/ns3_gazebo/scripts
    sudo ./nns_setup.py setup -c 20

# Build the ns-3 Mobility Program
Compile the `ns3_mobility` program that will provide a stationary antenna for `nns1` and moving antenna locations for nodes `nns2` and above:

    cd ~/gits/ns3_gazebo/ns3_testbed/ns3_mobility
    mkdir build
    cd build
    cmake ..
    make

# Build ROS2 Nodes
Build the ROS2 GS and robot testbed nodes:

    cd ~/gits/ns3_gazebo/ns3_testbed/ns3_testbed_nodes
    colcon build

# Set Global Variables for ROS2 Nodes
Add this to `.initrc` or run it directly:

    source ~/gits/ns3_gazebo/ns3_testbed/ns3_testbed_nodes/install/local_setup.bash

# Set Global Variables for ns-3
Define global variables so the `ns3_mobility` program can find ns-3 components when it runs.  Add this to your `.initrc` file:

    # ns-3 compatibility
    export LD_LIBRARY_PATH=~/repos/ns-3-allinone/ns-3.29/build/lib:$LD_LIBRARY_PATH
    export PATH=$HOME/repos/ns-3-allinone/ns-3.29/build/src/fd-net-device:$HOME/repos/ns-3-allinone/ns-3.29/build/src/tap-bridge:$PATH

# Define your Robot Scenario
Define your robot communication and QoS setup as described in https://github.com/nps-ros2/ns3_gazebo/wiki/Defining-your-Robot-Scenario.

# Demo 1 proof-of-concept
The ns3 testbed demo consists of these parts, each run in a separate command window:

* The ns-3 network simulator program supporting mobility and Wifi for 20 nodes.
* The testbed GUI showing communication latency and loss.
* The Ground Station and the robots, communicating as defined by settings in your spreadsheet.

## Start the ns-3 Program:

    cd ~/gits/ns3_gazebo/ns3_testbed/ns3_mobility/build
    ./ns3_mobility -c 20

## Start the Testbed GUI:

    cd ~/gits/ns3_gazebo/ns3_testbed/ns3_testbed_gui
    ./tg.py

## Start the GS and Swarm Robots
* A root shell is required to start robot nodes within their own network namespaces.
* Use your own CSV swarm setup file or use the default CSV setup file at `~/gits/ns3_gazebo/ns3_testbed/csv_setup/example1.csv`.

Start the root shell and the robots (R1, R2, R3, etc. depending on count) using the `testbed_runner` program:

    sudo /bin/bash
    cd ~/gits/ns3_gazebo/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner
    ./testbed_runner.py -n -p -c 20

`testbed_runner.py` supports several options:

* `-c` The count of ROS2 nodes to start.
* `-s` The CSV scenario setup file.
* `-n` Run the nodes in network namespaces instead of the system network space.
* `-p` Send received subscription metadata to the pipe that the GUI is listening to.
* `-v` Verbose, print out received subscription metadata and some other diagnostics.

# Demo 2: Scenario builder

* We run multiple nodes, for example one GS and nine robots, each in their own network namespace.
* My 4-CPU system does not keep up as manifested by CPU workload and pauses in ns-3 output.

## Input Data
Robot data and QoS settings are configured for each ROS2 node.  This example configures 39 robots:

![example1](screenshots/example1.png)

## Traffic Flow Monitor
Received packet traffic is refreshed once per second.  Index is the message number for the message.  Size is the size of the message received, in bytes.  Latency is the delay in microseconds.  Nine robots are monitored:

![ten_table](screenshots/ten_table.png)

## CPU Workload
This 4-CPU system does not always keep up, seen by one CPU always working at 100%:

![ten_workload](screenshots/ten_workload.png)

## ns-3 Positions
The ten GS and robot x y z positions are refreshed at 10Hz.  GS is stationary.  Some Robots move out of range.  This is seen in the output of the ns3 mobility program:

![ten_ns3](screenshots/ten_ns3.png)

# Comments

* Uses Linux `pipe` to flow data from GS to pipe.
* Uses custom codec to encode/decode data through pipe.
* GUI consumes data from pipe once per second.
* If a row in the GUI is blank, we zero the row.
* Latency is in microseconds and is calculated as `current_time - data_timestamp`.

# Demo 3: C++ Implementation
To ensure the lack of scalability is not a result of the Python implementation, we port the robot code from Python to C++.  Results shown indicate that there is still a bottleneck on one CPU.
## Setup
Setup is similar to setup for part 1 except for the part about ROS2 Nodes. 

### Build
Instead of building Python nodes at `ns3_testbed_nodes` we build C++ nodes at `cpp_testbed_runner`:

    cd ~/gits/ns3_gazebo/ns3_testbed/cpp_testbed_runner
    colcon build

### Set Global Variables
Add this to `.initrc` or run it directly:

    source ~/gits/ns3_gazebo/ns3_testbed/cpp_testbed_runner/install/local_setup.bash

### Start the C++ Robots
Launch the robots using the C++ `testbed_runner` program from the directory where Colcon built it, specifying to use pipes and network namespaces and to start 30 of them:

    sudo /bin/bash
    cd ~/gits/ns3_gazebo/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner
    ./testbed_runner -p -n -c 30

## Results
My 4-CPU system still does not keep up.  Ten nodes:
## CPU Workload
System monitor:

![ten_c_system_monitor](screenshots/ten_c_system_monitor.png)

`htop`:

![ten_c_htop](screenshots/ten_c_htop.png)
