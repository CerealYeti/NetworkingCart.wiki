# **Network on a Cart Configuration**  
## **Debreifing**  
The configuration of this network entailed the configuration of two layer 2 domains that can talk over layer 3. Each layer 2 domain is configured to be a router on a stick with an extra router, (router on a stick pg on CCNA book). The extra router is there so that a tap can be set up between the two routers to watch traffic, but we didn't have the equipment to set that up. The following will be a brief discussion of the [network](files/Draft_Design.pdf) and why it is configured that way it is.  

![Network Diagram](files/Draft_Design-1.png) 

The layer 2 domain on the right hand side of the map, consists of the switch BANANA and routers BUTTER and HORSE. BUTTER manages VLAN 100 and HORSE manages VLAN 200. BANANA's switchports 1-10 are given to VLAN 100 and switchports 11-20 are given to VLAN 200, each ethernet port on the switch correlates to one of these switchports, so whichever one you connect to will determine which VLAN you're in (see switch configuration section for more info). The BANANA's ports are divided up to into different VLANS to create two different broadcast domains, so they cannot talk to each other without a router. As mentioned above, only one router is necessary to manage traffic between two VLANs, but this particular network has two. Each router needs to be assigned an IP in the VLAN that it manages and in the routing VLAN and the management VLAN,each of these IPs will be a default gateway into that VLAN via that router, e.g. BUTTER needs an IP assigned in VLAN 100, 510, and 520 and HORSE an IP in VLANs 200, 510, and 530. The connection between BANANA and BUTTER and between BANANA and HORSE also need to be configured so that traffic can travel between them. Switchport 23 is physically wired to connect to HORSE and switchport 24 is likewise connected to BUTTER, the only extra configuration they need to be have trunking allowed on them (see trunking section). Now traffic can flow between the routers and the switch so. If two hosts are talking in the same VLAN then traffic remains doesn't go beyond the layer 2 domain and the switch can handle the traffic by itself. If a host in VLAN 100 wants to communicate to a host in VLAN 200 then BANANA will send the traffic over the trunk to BUTTER, BUTTER can see that the IP address is in a network managed by HORSE, so it will route the message to HORSE, and HORSE will then send the message over the trunk back to BANANA so it can broadcast the message in VLAN 200. The layer 2 domain on the right hand side of the network is configured the same.  
GEODUCK is a layer 3 switch that does manage an VLAN, but it is used to bridge the two layer 2 domains by configuring prot 23 on GEODUCK as routing port that has an IP in VLAN 530. GEODUCK's port 23 acts as a routing interface and has an IP in VLAN 530.  


# **Switch Configuration**

***!!!!!!MAKE SURE TO SAVE THE CONFIGURATION BY COPYING RUNNING CONFIG INTO STARTUP CONFIG!!!!!!***

## **Connect to the Console**
*****The password to all of the boxes to access enable mode is: clam_chowder*****

There are two primary ways that have been configured to access the configuration console. One is a serial line connection using the USB-to-RJ45 cable. To connect to the boxes to start configuring the hardware devices using a serial connection follow the steps below:
1. Connect the USB to the computer that will connect to the box.
2. Attach the RJ-45 side to the serial connection port on the switch or router
	- The Serial Port on the Switches are located on the front left side of the box behind the ethernet ports behind the door of the cart. 
	- The Serieal Port on the routers are located on the back side of the router next to the ethernet connections. The port is labeled Console with a light blue background.
3. Use software that supports serial connections. [Putty](https://www.putty.org/) is recommended since you won't run into screen drawing issues but you can use a utility such as screen to make the serial connection.

An easier (and quite a bit more efficient) way of configuring the switches and routers is to connect using ssh. This way you can configure all the switches and routers on one Layer 2 Domain from a single connection inside a VLAN. If you are unsure of how to connect directly to a VLAN you can look [[here|Home]]. To connect to a switch or router via ssh, use the directions below:
1. Determine the switch's or router's ip address. You can use the default gateway for the router, but it is recommended to use the ip address of the device in the Management VLAN. This ip is also the ip located inside the box of the router or switch in the [network diagram](files/Draft_Design.pdf). 
2. Open an ssh connection to the ip using the user ```admin``` with the password ```clam_chowder```. If you get an error, check below before going to google.
	- If you get an error message like ```Unable to negotiate with <some ip address> port 22: no matching key exchange method found. Their offer: diffie-hellman-group1-sha1```. The solution to this is to add the flag ```-oKexAlgorithms=+diffie-hellman-group1-sha1``` to your ssh connection.
	- If you get an error message like ```Unable to negotiate with <some ip address> port 22: no matching cipher found. Their offer: aes128-cbc,3des-cbc,aes192-cbc,aes256-cbc```. The solution is to add the flag ```-c <one of their offers>```
	- **These errors occur because the network hardware is using different protocols than the defaults used by ssh on most modern machines so you are telling your ssh connection to use non-standard key exchange algorithms and encryption methods**

**Exmaple of Connecting to Banana from VLAN100** 

```
ssh -oKexAlgorithms=+diffie-hellman-group1-sha1 -c aes128-cbc admin@10.254.253.243
```

To read about setting up ssh connection to the hardware boxes read further below in the [Configuring SSH](#Configuring-SSH) section.

## **Port Assignment**
To assign ports to a specific VLAN, the switch needs to believe there is a vlan that it can connect to. To do this you will configure the VLAN on the switch using the ``terminal configuration mode``:

```
	switch# config t
	switch(config)# vlan 100
```

It important to note that standard switches are a layer 2 network device and as such, they cannot manage VLANs themselves. They can only assign ports to VLANs. At the current stage, devices connected to the same VLAN would be able to talk with each other but you couldn't talk to devices on other VLANs. If you want to control the range of IP's that exist in a VLAN, extra steps are required. In the case of this project, routers were used to accomplish this task and is described further down.

Now that we have told the switch that the VLAN exists, we can now assign interfaces to that VLAN. Below is an example of assigning a range of interfaces to VLAN 100:

``switch(config)# int range fa0/1-10``

Now that we have selected our range of interfaces, we can assign them to a VLAN:

``enable(config-if-range)# switchport access vlan 100``

Configure the interface for vlan 510 (management)

```
	switch(config)#vlan 510
	switch(config-vlan)#int vlan 510
	switch(config-if)#ip address 10.254.253.243 255.255.255.248
```

We assign an ip address in the management VLAN so that we can later remotely connect to the device using this ip address using a protocol such as ssh or telnet. This would only be possible if you enabled and configured ssh and telnet on the device. For this project, since the entire network is isolated and you will always have physical access to the switches and routers for configuration over the serial port, this VLAN technically isn't needed. This is a standard industry practice though and serves as an important security measure as it changes the default access point that is assigned on VLAN 1 on an factory default switch and router. 

## **Trunking**

Trunking allows us to send the traffic from multiple VLANs across a single link, allowing us to cut down on the amount of hardware needed to communicate across the VLANs. Cisco supports two different trunking protocols: *Inter-Switch Link (ISL)*, which was created by Cisco before the IEEE standard, *802.1Q* was completed. In most case, use the *802.1Q* protocol as some modern Cisco devices no longer even support *ISL*.

Configuring a port for trunking is pretty straight forward; e.g. the trunk between router BUTTER and switch BANANA

1. enter *terminal configuration*
2. choose the interface port to configure 
3. assign trunk access to all the VLANs you want to connect to:

```
	switch(config)# int fa0/24 
	switch(config-if)# switchport mode trunk
```

The above command allows all traffic to and from the VLANs through the port.

# **Router Configuration**

## **Managing the VLAN**

First we will configure the router interface that will be used to configure all the sub-interfaces. First you will need to connect to the router and enter the *configuration terminal* to configure the f0/0 interface, or whatever interface you will be using to connect to the switch and tell it to never shutdown.

```
	router(config)# int f0/0
	router(config-if)# no shutdown
```

Configuring the sub-interface allows us to assign a subnet to the specified VLAN

1. Specify the VLAN to configure by appending the *VLAN-ID* to the interface configured as a default gateway
2. Assign a trunking protocol port that supports the given hardware (*802.1Q*)
3. Assign an ip address in the VLAN, **whatever manages the vlan needs to have an address that serves as a default gateway in the vlan**
4. (Extra) Standby will serve as a backup route for the VLAN, this is not necessary, if you configure standby, make sure to add the same Standby configuration with a lower priority to another router that can access the same VLAN.

```
	router(config)# int f0/0.100
	router(config-if)# encapsulation dot1Q 100
	router(config-if)# ip add 10.254.252.225 255.255.255.224 
```  
This needs to be done for every VLAN that the router needs direct access to. e.g. BUTTER needs to have an interface and an IP assigned in VLANs 100, 510, and 530. So interface f0/0.510 and f0/0.530 would also be configured, each with an IP in the subnet of the respective VLAN.   

## **Enhanced Internetwork Gateway Routing Protocol (*EIGRP*)**

*EIGRP* is Cisco's routing protocol which bridges the gap between classful and classless routing protocols. This pretty much means that it is a hybrid between a link-state and distance vector protocols.

The big advantage to using *EIGRP* is that we no longer have to tell other routers and multi-layer switches who their neighbors are, unlike when the *RIP* protocol is used. We also don't have to enable *RIP* on the ports that communicate to those neighbors. We can just turn it on and *EIGRP* will handle building and updating the network topology for us.  

*EIGRP* route discovery:  
First the router needs to discover its neighbors. Routers using *EIGRP* are only aware of their directly connected neighbors. A hello message is sent out to each of these neighbors and if the message is acknowledged with an ack message then that router is added to the routers neighbor list. A hello message is sent to all neighbors every 5 seconds (on fast bandwidth networks) and they are given 3 times that amount of time to respond, in this case 15 seconds. If the neighbor doesn't respond the neighbor router is assumed to be down. The message is sent out on the multicast address??? 
Second the router needs to discover the best routes to different subnets. Once neighbors are established they each send out their best routes and metrics to the subnets they linked to to all of their neighboring routers. Each router will then compare the different routes and metrics it has received from each neighbor and the best one will be added to the routers routing table.  

*EIGRP* requirements for neighborship:  
1)same autonomous system (as)  
2)same subnet  
3)same K values  
4)authentication (if it is being used)  

If a link from a router to a subnet is working it is called "passive".  
If a link from a router to a subnet is NOT working it is called "active".  


To enable *EIGRP* on the router:

1. Tell the router turn on *EIGRP* and assign it a network name, this network name will be consistent across all devices that need to communicate with each other
2. Tell the router what type of IP's are used in the network, ipv4 or ipv6, as well as assigning an autonomous-system number. (*This system number also needs to be consistent across devices*)
3. Tell the router what Network IP's it should look for while *EIGRP* is setting up, *you can add multiple network by executing the network command multiple times*

```
	router(config)# router eigrp 1
	router(config-router-if)# network 10.0.0.0
```

Next is to configure the link between our two routers. This can be done by assigning the ports that are connected to each other an ip with a submask of 30. In the expample below we used the subnet of 10.254.253.253/30

```
	router(config)# int f0/1
	router(config-if)# ip address 10.254.253.254 255.255.255.252
```

## **Layer 3 Switches** ##
When configuring layer 3 switches, the best way to think about it is probably as a cross between configuring a switch and a router. First go through and assign the switchports to specific vlans as we did [above](#Port-Assingment).  
Next, configure GEODUCKs port 23 to be a routing port instead of a switchport and then assign it an IP in VLAN 530.  
```
	switch(config-if)# no switchport
	swithch(config-if)# ip address 10.254.253.235 255.255.255.24  
```
BANANA port 22 configuration  

Enable trunking on switchport 24 on GEODUCK and switchport 22 on LEOPARD as before in the [trunking section](#Trunking). 
   
Unfortunately, without an expensive license GEODUCK cannot fully act a router, but only as a [stub router](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_eigrp/configuration/15-mt/ire-15-mt-book/ire-eigrp-stub-rtg.html). This means that it cannot use eigrp to route traffic over layer 3 automatically. So we needed to program static routes from each VLAN on one layer 2 domain to each VLAN on the other layer 2 domain. i.e. VLAN 100 and 200 each need a static route to VLAN 300 and 400. 

```
	router(config)# ip route <network address of vlan> <subnet mask of network> <address of first hop>
```

**Example of Static route from VLAN100 on Butter to VLAN300 on Razor**
```
	router(config)# ip route 10.254.252.160 255.255.255.224 10.254.253.235
```
In this case the ip address `10.254.253.235`, this is the ip address of Geoduck in the Routing VLAN 530, which is the first hop that needs to be made to reach VLAN 300. 

Then we need to tell Geoduck to redistribute static routes.

```
	GEODUCk(config)# router eigrp 1
	GEODUCK(config-router)# redistribute static
```  

## **Configuring SSH**
There are some prerequisites to configuring ssh via the Cisco IOS. These include setting a *hostname* and *domain name* on the switch or router. To do this simply enter ```switch/router(config)# hostname <hostname>``` and ```switch/router(config)# ip domain-name <domain name>``` while in *configuration mode* (conf t while in enable mode). While setting a hostname, the hostname will appear as the console prompt. For our configuration this is just the name of the switch or router on the [network diagram](files/Draft_Design.pdf). 

Next we need to generate a key pair so that we can enable ssh. To do this we will type the following command:

``` 
	switch/router(config)# crypto generate key rsa
```

You will then be prompted to enter a bit length for the key. We used *1024 bit* keys. Next we will need to choose our ssh version. We used *version 2* but Cisco also offers *version 1*. At this point we can also configure other options for ssh such as time out and how many authentication tries are available. To do this type:

``` 
	switch/router(config)# ip ssh version 2
	switch/router(config)# ip ssh time-out <seconds>
	switch/router(config)# ip ssh authentication-retries <number of retries>
```

The last step to setup ssh is to configure the [vty](https://ipwithease.com/what-is-meaning-of-line-vty-0-4-in-configuration-of-cisco-router-or-switch/) (*virtual teletype*) lines for the ssh connections. The vty lines are what the ssh connection will actually use to create a console on the router or switches. To configure the vty lines, the following is needed:

``` 
	switch/router(config)# line vty 0 4
	switch/router(config-line)# transport input ssh
	switch/router(config-line)# login local
```

## **SPAN cofiguration**
To setup a span on a specific switchport there are to simple steps to follow in configuration mode on the switch:

1. Tell the switch what sources you want the span to monitor, these can be vlan's or interface devices.

```
	switch(config)# monitor session <number> source vlan <vlan id>
	switch(config)# monitor session <number> source interface <interface id>
```
2. Tell the switch the destination to send all of the mirrored data to.
```
	switch(config)# monitor session <number> desitnation interface <interface id>
```

**Example of SPAN for VLAN 100 and 200 on Banana**
```
	switch(config)# monitor session 1 source vlan 100
	switch(config)# monitor session 1 source vlan 200
	switch(config)# montior session 1 destination interface fa0/21
```

To read more about SPAN on Cisco you can read more [here](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swspan.html)