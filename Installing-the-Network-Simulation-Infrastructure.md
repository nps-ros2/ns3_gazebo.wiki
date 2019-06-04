# Motivation
It is not practical to test robot autonomy logic and Wifi performance using real robots because it is expensive to test with real robots and real robots can get damaged during autonomy logic failure or network communication failure.

Here are the components involved, along with their associated problems:

* Robot autonomy logic - logic may fail
* Physical robot and enviornment - costly
* Wifi network communication - channel may get congested, robot may move out of range

Here is an illustration showing these components:

![Real robots](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/real.png)

Instead of using real robots, we simulate everything on one computer:

* Robot autonomy logic
* Simulated robot physics motion
* Simulated Wifi network communication

# Simulation
We offer two simulation approaches:

* No robot autonomy:
  * Motion is controlled by the ns-3 2D random walk mobility model
  * Wifi is simulated using ns-3

* Robot autonomy
  * Motion is controlled using the Gazebo physics engine
  * Wifi is simulated using ns-3

In both cases:

* A **ns-3 application** runs to provide Wifi network simulation.
* **Network Namespaces (nns)** provide network separation so that ROS2 messages communicate across simulated Wifi.

## No Robot Autonomy
In this approach, ns-3 manages motion control and Wifi:

![Simulated motion](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/simulated_motion.png)

## Robot Autonomy
In this approach:

* **Autonomy** logic runs within isolated Network Namespaces.  Robot communication between network namespace domains will have their Wifi communication (latency, loss, etc) modeled based on antenna location modeled by Gazebo physics.  This works because Gazebo forwards antenna locations to the ns-3 Network Simulator for positional antenna modeling.
* **Physics** for controlling robot mobility is managed in the Gazebo physics engine.

Here is an illustration of this simulation where the robot physics is modeled using the Gazebo robot simulation engine:

In this approach mobility is modeled within Gazebo and is controlled by robot autonomy:

![Flows between components](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/simulated_flows.png)

There are several data flow paths:

* (1) shows data flowing between robot autonomy components through the simulated Wifi network.
* (2) shows the direct link between a robot's autonomy and its physics component within Gazebo.
* (3) shows the data flow from Gazebo to ns-3, keeping ns-3 up to date about antenna positions.

# Setup
Setup for this demo includes the following installation:

* The ROS2 environment, see [[Installing the ROS2 Environment]]
* The ns-3 (ns-3.29) Network Simulator
* The ns-3 Wifi Emulator Program
* Network Namespaces and their network setup
* Global Variables

Once setup is complete we run the talker-listener demo between separate network namespaces and between Gazebo and the host.

# Install the ROS2 environment
Install the ROS2 environment, see [[Installing the ROS2 Environment]].

# Install Network Namespaces and Network Topology
Install network namespaces and connect the network:

    cd ~/gits/ns3_gazebo/scripts
    sudo ./nns_setup.py setup

Here is the resulting network namespace and network topology.  The setup script creates five namespaces instead of just the two shown here:

![network namespace and network topology](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/nns_simple.png)

Where:

* Robot autonomy happens across simulated ns-3 Wifi using subnet 10.0.0.
* Robot physics happens directly with Gazebo on the host using separate individual subnets: 10.0.1, 10.0.2, etc.

Note: When done, you may remove network namespaces and associated network settings by running `nns_setup.py` with the `teardown` option:

    cd ~/gits/ns3_gazebo/scripts
    sudo ./nns_setup.py teardown

After teardown you may verify that the additional network setup and the network namespaces have been removed:

    ip a
    sudo ip netns list

# Install ns-3
Download ns-3.29 into `~/repos` using Mercurial (hg).
We will use the ns-3 Network Simulator to simulate Wifi communication between robots:

    sudo apt-get install mercurial
    mkdir ~/repos
    cd ~/repos
    hg clone http://code.nsnam.org/ns-3-allinone
    cd ns-3-allinone
    ./download.py -n ns-3.29

Fix ns-3.29 sudo bug: In file `~/repos/ns-3-allinone/ns-3.29/wscript` change line `program.create_task("SuidBuild")` to `program.create_task("SuidBuild_task")`.

Using the ns-3 `waf` build tool configure and build ns-3 from source:

    cd ~/repos/ns-3-allinone/ns-3.29
    ./waf configure --enable-sudo
    ./waf build

