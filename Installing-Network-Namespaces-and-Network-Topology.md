Install network namespaces and their network devices by running the `nns_setup.py` script as root.

Network namespaces allow multiple separate networks to exist on your system at once.  Commands that set up or configure to work in network namespaces require root privilege.

Options for `nns_setup.py` include:

* `--count <count>`, default five to set up network namespaces `nns1`, `nns2`, ... .
* `--include_direct` to include direct connections between network namespaces and the host.  To simplify your configuration, do not use this option unless you know you need it.

Here is the default setup, with five network namespaces and Wifi ports:

![nns_wifi_only](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/nns_wifi_only.png)

It is invoked by typing:

    cd ~/gits/ns3_gazebo/scripts
    sudo ./nns_setup.py setup

Here is a setup with two network namespaces, Wifi ports, and connections to the Host.  In this setup, the host connections are used to communicate with Gazebo.  In the future we may drop the `--include_direct` option in preference to communicating to the host through Unix Pipes because of the network communication burden.

![nns_simple with direct](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/nns_simple.png)

It is invoked by typing:

    cd ~/gits/ns3_gazebo/scripts
    sudo ./nns_setup.py setup --count 2 --include_direct

Notes:

* You can check that your network namespaces and devices are installed by typing:

      sudo ip netns list
      ip a

* You can remove your configuration by restarting your system or by typing `teardown` instead of `setup, for example:

      cd ~/gits/ns3_gazebo/scripts
      sudo ./nns_setup.py teardown

# Technical Details
## nns and Network Setup
Script `nns_setup.py` installs several configurations:

* Network namespaces (nns)
* Loopback
* Wifi network
* Direct (optional, may be discontinued)

Here is the setup diagram:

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

## Wifi Infrastructure Mode
Above we created Wifi virtual Ethernet devices.  To use Wifi Infrastructure mode we must configure these virtual Ethernet devices to provide 802.1x Wifi Infrastructure support.  This support applies to the virtual Ethernet devices inside the network namespaces.  This support does not directly relate to the ns-3 Tap devices that these virtual Ethernet devices connect to.  Although configuring the virtual devices inside our network namespaces is not part of ns-3, MAC configurations for these virtual Ethernet devices and for ns-3 should match.

Here we describe configuring two virtual Ethernet devices for Wifi Infrastructure mode: `wifi_veth1` as the Access Point (AP) and `wifi_veth2` as a station (Sta).

Configuration consists of creating several configuration files and running tools `hostapd` and `wpa_supplicant` giving configuration files as parameters.

Tool `hostapd` is not installed by default, so install it:

    sudo apt install hostapd


