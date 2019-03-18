In this demo we set up and run ROS2 talker and listener nodes in separate Network Namespaces communicating through a Wifi network simulated using ns-3 and communicating with the host:

* ROS2 autonomy communicates over Wifi
* ROS2 physics communicates directly with Gazebo running on the host.

# Setup
Setup for this demo includes the following installation:

* The ROS2 environment:
    * Ubuntu 18
    * Scripts and programs contained in this repository (tailored for Ubuntu 18 and ROS2 Crystal)
    * ROS2 Crystal
    * Security Keys for ROS2 topics
* ns-3 (ns-3.29)
* ns-3 Wifi Emulator Program
* Network Namespaces and their network setup
* Global Variables

Once setup is complete we run the talker-listener demo between separate network namespaces and between namespaces and the host.

# Install the ROS2 environment
Install the ROS2 environment, see [[Installing the ROS2 Environment]].

# Install ns-3
Download ns-3.29 into `~/repos` using Mercurial (hg):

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

# Build the ns-3 Wifi Eemulator Program
Copy `lxc_ns3_wifi` Wifi emulator program from the repository to the ns-3 `scratch/` path, then build it.  This program will simulate the Wifi network between robot nodes:

    cd ~/repos/ns-3-allinone/ns-3.29
    mkdir scratch
    cp ~/git/ns3_gazebo/src/lxc_ns3_wifi.cc scratch
    ./waf build

# Install Network Namespaces and Network Topology
Install network namespaces and connect the network:

    cd ~/git/ns3_gazebo/scripts
    sudo ./nns_setup.py setup

Here is the resulting network namespace and network topology, but with five namespaces instead of just two:

![network namespace and network topology](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/nns_simple.png)

Where:

* Robot autonomy happens across simulated ns-3 Wifi using subnet 10.0.0.
* Robot physics happens directly with Gazebo on the host using separate individual subnets: 10.0.1, 10.0.2, etc.

Note: You may remove network namespaces and associated network settings by running `nns_setup.py` with the `teardown` option:

    cd ~/git/ns3_gazebo/scripts
    sudo ./nns_setup.py teardown


# Run the Talker Listener Demo
Run the Demo using ns-3 and the namespaces.  Use Wireshark, if desired, to capture and inspect Network traffic.

Open a window and start the ns-3 Wifi network simulator:

    cd ~/repos/ns-3-allinone/ns-3.29
    ./waf --run lxc_ns3_wifi

Open a window and start a bash process that uses network namespace `nns1`:

    sudo ip netns exec nns1 /bin/bash

and start a talker

    ros2 run demo_nodes_cpp talker

Open a window for another network namespace:

    sudo ip netns exec nns2 /bin/bash

and start a listener

    ros2 run demo_nodes_cpp listener

Several talker/listener test combinations are interesting and may be validated using Wireshark:

* Host talker to multiple listeners.
* nns talker to multiple nns listeners with ns3.
* nns talker to multiple nns listeners with ns3 turned off; listeners will stop listening.

# Next
We install Gazebo and run the Differential Drive demo in [[Editing ROS2 ns3 Gazebo Demo Part 2]].