# **Switch Configuration**

## **Port Assignment**
To assign ports to a specific VLAN, the switch needs to believe there is a vlan that it can connect to. To do this you will configure the VLAN on the switch using the ``terminal configuration mode``.

``switch# config t``

``switch(config)# vlan 100``

It important to note that standard switches are a layer 2 network device and as such, they cannot manage VLANs themselves. They can only assign ports to the VLANs that you told exist. At the current stage, devices connected to the same VLAN would be able to talk with each other but you couldn't talk to devices on other VLANs. If you want to control the range of IP's that exist in a VLAN, extra steps are required. In the case of this project, routers were used to accomplish this task and is described further down.

Now that we have told the switch that the VLAN exists, we can now assign interfaces to that VLAN. Below is an example of assigning a range of interfaces to VLAN 100:

``switch(config)# int range fa0/1-10``

Now that we have selected our range of interfaces, we can assign them to a VLAN:

``enable(config-if-range)# switchport access vlan 100``

Configure the interface for vlan 510 (management)

`switch(config)#vlan 510`

`switch(config)#int vlan 510`

``switch(config)#ip address 10.254.253.243 255.255.255.248``

We assign an ip address in the management VLAN because every networked device in the management VLAN needs to have a default gateway so that the device can be remotely managed through the management VLAN. This is the IP address that you would connect in order to remotely configure the switches and routers if you enabled the ssh or telnet on the devices. For this project, since the entire network is isolated and you will always have physical access to the switches and routers for configuration over the serial port, this VLAN technically isn't needed. This is a standard industry practice though and serves as an important security measure as it changes the default access point that is assigned on VLAN 1 on an factory default switch and router.

## **Trunking**
Trunking allows us to send the traffic from multiple VLANs across a single link, allowing us to cut down on the amount of hardware needed to communicate across the VLANs.

Configuring a port for trunking is pretty straight forward, enter *terminal configuration* and then:


1. choose the interface port to configure: ``int fa0/24 ``
2. assign trunk access to all the VLANs you want to connect to:``switchport trunk allowed vlan 100,200,510,530``


# **Router Configuration**
Create the VLAN
On the router:
configure the f0/0 interface
> int f0/0
> ip add 192.168.99.1 255.255.255.252 <-- ip for class B network with only two devices in range

configure the subinterface, which will determine the subnet for the vlan
> int f0/0.100 <-- for vlan
> encapsulation dot1Q 100
> ip add 10.254.252.225 255.255.255.224 <- starting address in 10.254.252.224/27 **whatever manages the vlan needs to have an address in the vlan**
> standby 0 ip 10.254.252.227
> standby 0 priority 10

Enabling EIGRP on router
> router eigrp isoNet
> address-family ipv4 autonomous-system 666
> network 10.0.0.0

Configure interface between routers f0/1
>int f0/1
>ip address 10.254.254.254 255.255.255.252
!!!!!!MAKE SURE TO SAVE BY COPYING RUNNING CONFIG INTO START UP CONFIG!!!!!!
