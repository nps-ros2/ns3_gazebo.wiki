Install network namespaces and their network devices by running the `nns_setup.py` script as root.

Network namespaces allow multiple separate networks to exist on your system at once.  Commands that set up or configure to work in network namespaces require root privilege.

Options for `nns_setup.py` include:

* `--count <count>`, default five to set up network namespaces `nns1`, `nns2`, ... .
* `--include_direct` to include direct connections between network namespaces and the host.  To simplify your configuration, do not use this option unless you know you need it.

Here is the default setup, with five network namespaces and Wifi ports:

![nns_wifi_only](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/nns_wifi_only.png)

Here is a setup with two network namespaces, Wifi ports, and connections to the Host.  In this setup, the host connections are used to communicate with Gazebo.  In the future we may drop the `--include_direct` option in preference to communicating to the host through Unix Pipes because of the network communication burden.

![nns_simple with direct](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/nns_simple.png)

:

    cd ~/gits/ns3_gazebo/scripts
    sudo ./nns_setup.py --suppress_direct setup

Here is the resulting network namespace and network topology with wifi network devices set up:

![nns_wifi_only](https://github.com/nps-ros2/ns3_gazebo/blob/master/drawings/nns_wifi_only.png)

![nns_wifi_only](uploads/2a2a1699fc96c6cd1c596041d29e5156/nns_wifi_only.png)

Notes:

* You can check that your network namespaces and devices are installed by typing:

      sudo ip netns list
      ip a

* You can remove your configuration by restarting your system or by typing:

      cd ~/gits/ns3_gazebo/scripts
      sudo ./nns_setup.py --suppress_direct teardown
