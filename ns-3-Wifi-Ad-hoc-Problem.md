# Problem
Ping fails when running ns-3 to simulate Wifi Infrastructure mode with real nodes and simulated networks via ns-3 Tap.  Specifically, ping Station from AP results in ping hang and ping AP from Station results in Destination Host Unreachable.

# Problem Enviornment
Ubuntu 18.4 with ns-3.29

## Network Namespace and Network Device Configuration
Set up network namespaces `nns1` and `nns2` and network devices for each using root privilege.  This provides address 10.0.0.1 for AP at nns1 and 10.0.0.4 for Sta at nns2:

Setup for nns1:

    ip link add wifi_veth1 type veth peer name wifi_vethb1
    ip address add 10.0.0.2/24 dev wifi_vethb1
    ip link set wifi_veth1 netns nns1
    ip netns exec nns1 ip addr add 10.0.0.1/24  dev wifi_veth1
    ip link add name wifi_br1 type bridge
    ip link set wifi_br1 up
    ip link set wifi_vethb1 up
    ip netns exec nns1 ip link set wifi_veth1 up
    ip link set wifi_vethb1 master wifi_br1
    ip tuntap add wifi_tap1 mode tap
    ip addr flush dev wifi_tap1
    ip address add 10.0.0.3/24 dev wifi_tap1
    ip link set wifi_tap1 up
    ip link set wifi_tap1 master wifi_br1

Setup for nns2:

    ip link add wifi_veth2 type veth peer name wifi_vethb2
    ip address add 10.0.0.5/24 dev wifi_vethb2
    ip link set wifi_veth2 netns nns2
    ip netns exec nns2 ip addr add 10.0.0.4/24  dev wifi_veth2
    ip link add name wifi_br2 type bridge
    ip link set wifi_br2 up
    ip link set wifi_vethb2 up
    ip netns exec nns2 ip link set wifi_veth2 up
    ip link set wifi_vethb2 master wifi_br2
    ip tuntap add wifi_tap2 mode tap
    ip addr flush dev wifi_tap2
    ip address add 10.0.0.6/24 dev wifi_tap2
    ip link set wifi_tap2 up
    ip link set wifi_tap2 master wifi_br2

# ns-3 Program
Compile the ns-3 test program to connect nns1 and nns2 with a mode: adhoc, infrastructure, or csma:

`ns3_wifi_tap_test.cpp`

# Run the Test

* Start nns1 in a window: open a window and type:

      sudo /bin/bash
      ip netns exec nns1 /bin/bash

* Start nns2 in a window: open a window and type:

      sudo /bin/bash
      ip netns exec nns2 /bin/bash

* Start the ns-3 test program in a window: open a window and type:

      cd <your path>
      ./ns3_wifi_tap_test

* Now check to see if ping works:

  From nns1 AP window type:

      ping 10.0.0.4

  From nns2 Sta window type:

      ping 10.0.0.1

* Try other ns3 modes: Type `Ctrl-C`, restart with `./ns3_wifi_tap_test -m adhoc` or `./ns3_wifi_tap_test -m csma` and see if ping works.  You do not need to restart the windows running nns1 and nns2.


# References

* Real nodes and simulated networks: https://www.nsnam.org/wiki/HOWTO_make_ns-3_interact_with_the_real_world
* ns-3's example of Real nodes, simulated networks, Wifi Ad hoc: https://www.nsnam.org/doxygen/tap-wifi-virtual-machine_8cc_source.html
* ns-3's example of Wifi Infrastructure: The ns-3 Wi-Fi Module Documentation, Release ns-3-dev, January 12, 2016 p. 17.
* Similar trouble with ns-3 Wifi Adhoc mode when using Tap devices: Model of HTTP Adaptive Video Streaming, Dmytro Kasianenko, https://core.ac.uk/download/pdf/44398769.pdf, p. 22, accessed August 21, 2019.

