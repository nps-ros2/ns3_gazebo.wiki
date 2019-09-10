Install network namespaces and their network devices by running the `nns_setup.py` script as root.

Network namespaces allow multiple separate networks to exist on your system at once.  Commands that set up or configure to work in network namespaces require root privilege.

Options for `nns_setup.py` include:

* `--count <count>`, default five to set up network namespaces `nns1`, `nns2`, ... .
* `--include_direct` to include direct connections between network namespaces and the host.  To simplify your configuration, do not use this option unless you know you need it.

Here is the default setup, with five network namespaces and Wifi ports:

![nns_wifi_only](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/nns_wifi_only.png)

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

## Wifi Infrastructure Mode
Wifi infrastructure mode does not work.  Ping does not work.  More on this elsewhere.  The rest of this page provides links and examines a hostapd effort that did not work.

* GS attempts to ping Sta: destination host unreachable.
* STA attempts to ping GS: ping request hangs.

Examples in ns-3 place packets directly onto the WifiNetDevice.  Maybe device configuration above ns-3 is required.    Below we attempt this configuration by configuring the virtual Ethernet devices inside the network namespaces.  These devices are above the Tap devices.

Here we describe configuring two virtual Ethernet devices for Wifi Infrastructure mode: `wifi_veth1` as the Access Point (AP) and `wifi_veth2` as a station (Sta).

Configuration consists of creating several configuration files and running tools `hostapd` and `wpa_supplicant` giving configuration files as parameters.Setup for nns1:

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

Tool `hostapd` is not installed by default, so install it:

    sudo apt install hostapd

Some links:

* ns-3 Wifi AP state machine API, `ns3::ApWifiMac`, https://www.nsnam.org/doxygen/classns3_1_1_ap_wifi_mac.html, Wifi MAC high Sta API, `ns3::StaWifiMac`, https://www.nsnam.org/doxygen/classns3_1_1_sta_wifi_mac.html, 802.11 SSID information element, `ns3::Ssid`, https://www.nsnam.org/doxygen/classns3_1_1_ssid.html#details.
* ns-3 `WifiNetDevice` documentation: https://www.nsnam.org/reviews/2016/socis-final/wifi-user.html, https://www.nsnam.org/reviews/2016/socis-final/wifi-user.html.
* Wifi source code examples, ns3's `/examples/wireless/` directory.
* wpa_supplicant: https://wiki.archlinux.org/index.php/WPA_supplicant
* hostapd.conf template: http://web.mit.edu/freebsd/head/contrib/wpa/hostapd/hostapd.conf
* Wireless netrowk configuration: https://wiki.archlinux.org/index.php/Wireless_network_configuration#Get_the_name_of_the_interface
* Configuring veth: http://sources.buildroot.org/iwd/git/doc/8021x-wired-testing.txt
* About implementing 802.11ah for ns-3: https://www.researchgate.net/publication/301328811_Implementation_and_validation_of_an_IEEE_80211ah_module_for_NS-3#pf5
* Generate ca_cert ca.pem certificate: https://github.com/sensepost/hostapd-mana/wiki/Creating-PSK-or-EAP-Networks
* wpa_supplicant/hostapd doc: https://w1.fi/wpa_supplicant/devel.  `wpa_supplicant.conf`: https://linux.die.net/man/5/wpa_supplicant.conf
* WifiMacHelper, ttps://www.nsnam.org/doxygen/classns3_1_1_wifi_mac_helper.html: "By default, it creates an Adhoc MAC layer without QoS".

We will create configuration files in `~/gits/ns3_gazebo/ns3_testbed2/config`.

Create `hostapd.conf` file for each virtual Ethernet device, ref http://sources.buildroot.org/iwd/git/doc/8021x-wired-testing.txt.

`hostapd_nns1.conf`:

    interface=wifi_veth1
    ssid=wifi-default
    driver=wired
    ieee8021x=1
    use_pae_group_addr=1
    eap_server=1
    eap_user_file=hostapd.eap_user
    ca_cert=newcertca.crt
    server_cert=newcertca.crt

`hostapd_nns2.conf`:

    interface=wifi_veth2
    ssid=wifi-default
    driver=wired
    ieee8021x=1
    use_pae_group_addr=1
    eap_server=1
    eap_user_file=hostapd.eap_user
    ca_cert=newcertca.crt
    server_cert=newcertca.crt

These need files `hostapd.eap_user` and `newcertca.crt`.

Create `hostapd.eap_user`, ref. http://sources.buildroot.org/iwd/git/doc/8021x-wired-testing.txt.  Put in this or equivalent:

    # Phase 1 users
    *	PEAP
    # Phase 2
    "test"	MSCHAPV2	"password"	[2]

Create `newcertca.crt`, ref. https://github.com/sensepost/hostapd-mana/wiki/Creating-PSK-or-EAP-Networks:

    openssl genrsa -out server.key 2048
    openssl req -new -sha256 -key server.key -out csr.csr
    openssl req -x509 -sha256 -days 365 -key server.key -in csr.csr -out server.pem
    ln -s server.pem newcertca.crt

# Try
Note: This failed.  It is included for completeness.
Start ns-3:

    cd ~/gits/ns3_gazebo/ns3_testbed2/ns3_mobility/build
    ./ns3_mobility2 -c 2


Run this from your nns window or use sudo and configure veth before moving it to nns.  From nns window:

nns1:

    cd ~/gits/ns3_gazebo/ns3_testbed2/config
    ip netns exec nns1 /bin/bash
    hostapd hostapd_nns1.conf

nns2:

    cd ~/gits/ns3_gazebo/ns3_testbed2/config
    ip netns exec nns2 /bin/bash
    hostapd hostapd_nns2.conf


Now for `wpa_supplicant`, ref. http://sources.buildroot.org/iwd/git/doc/8021x-wired-testing.txt:

Create `wpa_supplicant.conf` configuration file:

    ap_scan=0
    fast_reauth=1
    network={
        ssid="wifi-default"
        scan_ssid=0
        key_mgmt=IEEE8021X
        eap=PEAP
        phase2="auth=MSCHAPV2"
        identity="test"
        password="password"
        ca_cert="newcertca.crt" # replace with your CA certificate path
    }

Run `wpa_supplicant` from nns:

    wpa_supplicant -i <veth1> -c <nns_specific_wpa_supplicant.conf

# Demo of Infrastructure Failure
This section presents demo code that we can put online to ask about the Infrastructure failure.  Summary:

* State the problem.
* State the problem environment.
* Present configuration for two Tap devices and two network namespaces.
* Provide ns-3 code where users select the Ad hoc (working) or Infrastructure (failing) mode.
* Provide instructions for running the two demos.
* Cite references to ad hoc and Infrastructure examples.  Cite reference to https://core.ac.uk/download/pdf/44398769.pdf which describes the Infrastructure failure we also are encountering.
* Present configuration for two Tap devices and two network namespaces.

See page ns-3 Wifi Ad hoc Problem.

