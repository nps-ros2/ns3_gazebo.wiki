Network namespaces allow multiple separate Wifi networks to exist on one system.

Install network namespaces and their virtual network devices by running the `nns_setup.py` script as root:

    cd ~/gits/ns3_gazebo/scripts
    sudo ./nns_setup.py setup

Network namespaces are named `nns1`, `nns2`, ... `nns30`.  The IP for each is 10.0.0.1, 10.0.0.4, etc, respectively.  The default number of namespaces created is 30.  To uninstall, type `sudo ./nns_setup.py teardown` or reboot.



Here is the default setup, with five network namespaces and Wifi ports:

![nns with 4 Wifi](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/nns_simple4.png)

The network device of each network namespace is connected to a Linux Tap device.  By itself, this does nothi

Perform this setup by typing:

    cd ~/gits/ns3_gazebo/scripts
    sudo ./nns_setup.py setup

Here is a setup with two network namespaces, Wifi ports, and connections to the Host.  In this setup, the host connections are used to communicate with Gazebo.  In the future we may drop the `--include_direct` option in preference to communicating to the host through Unix pipes to avoid host-side network complexity.

![nns_simple with direct](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/nns_simple.png)

Perform this setup by typing:

    cd ~/gits/ns3_gazebo/scripts
    sudo ./nns_setup.py setup --count 2 --include_direct

Notes:

* You can check that your network namespaces and devices are installed by typing:

      sudo ip netns list
      ip a

* You can remove your configuration by restarting your system or by typing `teardown` instead of `setup`, for example:

      cd ~/gits/ns3_gazebo/scripts
      sudo ./nns_setup.py teardown

# Technical Details
## nns and Network Setup
Script `nns_setup.py` installs network namespaces and network interfaces:

* Network namespaces (nns)
* Loopback
* Wifi network
* Direct (optional, may be discontinued)

Here is the setup for two namespaces:

![nns detail](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/nns_wifi_detail.png)

### nns

    ip netns add nns1
    ip netns add nns2

### Loopback

    ip netns exec nns1 ip link set dev lo up
    ip netns exec nns2 ip link set dev lo up

### Wifi Network
Setup for nns1:

    ip link add wifi_veth1 type veth peer name wifi_vethb1
    ip address add 10.0.0.2/9 dev wifi_vethb1
    ip link set wifi_veth1 netns nns1
    ip netns exec nns1 ip addr add 10.0.0.1/9  dev wifi_veth1
    ip link add name wifi_br1 type bridge
    ip link set wifi_br1 up
    ip link set wifi_vethb1 up
    ip netns exec nns1 ip link set wifi_veth1 up
    ip link set wifi_vethb1 master wifi_br1
    ip tuntap add wifi_tap1 mode tap
    ip addr flush dev wifi_tap1
    ip address add 10.0.0.3/9 dev wifi_tap1
    ip link set wifi_tap1 up
    ip link set wifi_tap1 master wifi_br1

Setup for nns2:

    ip link add wifi_veth2 type veth peer name wifi_vethb2
    ip address add 10.0.0.5/9 dev wifi_vethb2
    ip link set wifi_veth2 netns nns2
    ip netns exec nns2 ip addr add 10.0.0.4/9  dev wifi_veth2
    ip link add name wifi_br2 type bridge
    ip link set wifi_br2 up
    ip link set wifi_vethb2 up
    ip netns exec nns2 ip link set wifi_veth2 up
    ip link set wifi_vethb2 master wifi_br2
    ip tuntap add wifi_tap2 mode tap
    ip addr flush dev wifi_tap2
    ip address add 10.0.0.6/9 dev wifi_tap2
    ip link set wifi_tap2 up
    ip link set wifi_tap2 master wifi_br2

## Network Domains
We used a subnet mask of `/9` to maximize the number of connections in our Wifi network.  It turns out that this was unnecessary because ad-hoc mode cannot support much more than ten connections.  We should go back to standard `/24`for a default size of 253.
