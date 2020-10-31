# ***Welcome to the NetworkingCart wiki!***

***

# **The Network**
A pdf map of the networking cart can be found [here](files/Draft_Design.pdf "Network Design")

***

# **The Network**  
The configuration of this network entailed the configuration of two layer 2 domains that can talk over layer 3. Each layer 2 domain is configured to be a router on a stick with an extra router. For a better understanding of the router on stick design and purpose look at the routers and switches chapter of a CCNA guide textbook, that's what we did. The extra router is there so that a tap can be set up between the two routers to watch traffic, but we didn't have the equipment to set that up. The following will be a brief discussion of the network and why it is configured the way it is.  

### **Important note on the network map!!!**
The drawing of the network map isn't quite accurate. The network's netmask is labeled incorrectly, it has 10.255.252.0/23 when it should be 10.254.252.0/23. Also VLAN 400's netmask is labeled incorrectly, it has 10.254.252.128/29, it should be 10.254.252.128/27. 

 ![Network Diagram](files/Draft_Design-1.png)
The layer 2 domain on the right hand side of the map, consists of the switch BANANA and routers BUTTER and HORSE. BUTTER manages VLAN 100 and HORSE manages VLAN 200. BANANA's switchports 1-10 are given to VLAN 100 and switchports 11-20 are given to VLAN 200, each ethernet port on the front of the cart correlates to one of these switchports, so whichever one you connect to will determine which VLAN you're in (see [port configuration](https://github.com/CerealYeti/NetworkingCart/wiki/Configuration#port-assignment) for more info). BANANA's ports are divided up to into different VLANS to create two different broadcast domains, so they cannot talk to each other without a router.  
As mentioned above, only one router is necessary to manage traffic between two VLANs, but this particular network has two. Each router needs to be assigned an IP in the VLAN that it manages as well as in the routing VLAN and the management VLAN. Each of these IPs will be a default gateway into that VLAN via that router, e.g. BUTTER needs an IP assigned in VLAN 100, 510, and 520 and HORSE an IP in VLANs 200, 510, and 530.  
The connection between BANANA and BUTTER and between BANANA and HORSE also needs to be configured so that traffic can travel between them. Switchport 23 is physically wired to connect to HORSE and switchport 24 is likewise connected to BUTTER, the only extra configuration they need is to have trunking allowed on them (see [trunking protocol configuration](https://github.com/CerealYeti/NetworkingCart/wiki/Configuration#trunking) for more info). Now traffic can flow between the routers and the switch.  
If two hosts are talking in the same VLAN then traffic doesn't go beyond the layer 2 domain and the switch can handle the traffic by itself. If a host in VLAN 100 wants to communicate to a host in VLAN 200 then BANANA will send the traffic over the trunk to BUTTER, BUTTER can see that the IP address is in a network managed by HORSE, so it will route the message to HORSE, and HORSE will then send the message over the trunk back to BANANA so it can broadcast the message in VLAN 200. The layer 2 domain on the right hand side of the network is configured the same.  
GEODUCK is a layer 3 switch that does not manage a VLAN, but it is used to bridge the two layer 2 domains by configuring port 23 on GEODUCK as a routing port that has an IP in VLAN 530 (see [layer 3 switch configuration](https://github.com/CerealYeti/NetworkingCart/wiki/Configuration#layer-3-switches) for more info).

***

# **How to Connect**  
***!!!make sure wifi is turned off when using network!!!***
This will ensure that your requests are being sent through the correct interface when connected to the cart. If it is not turned off you will have to specify the device that you want specific commands to operate on otherwise it will probably default to the wireless device since it is actually connected to the internet.

### **Static Ip Assignment**
To connect to the cart, we need to assign each machine that connects a static ip address. To keep track of ip's if multiple machines are connected it is recommended to use [this](files/Network_Documentation.pdf) document.

You will first need to determine a valid ip address in the VLAN ip range. To determine this look at the ip ranges of the VLANs look at the network diagram [here](files/Draft_Design.pdf). The default gateway for the VLAN will always be the first address in the range so if you have a network at ```10.254.252.224/27```, the default gateway will be ```10.254.252.225```. You can also use something like [IpCalc](http://www.http://jodies.de/ipcalc) if you are unsure what ip's are in the range and what the subnet mask is.

Now to connect to the cart. Go into the network settings of whatever machine you are using.

For Windows, this would be ```Control Panel->Network and Sharing Center->Change Adapter Settings```, then right clicking the appropriate device and selecting ```Properties->IPv4```. Here you can now assign yourself a static ip, subnet mask, and default gateway for the VLAN.

For Linux, every distribution is a little different because they use different network managers, but the principle remains the same. Go into network settings, edit the correct device and assign yourself a static ip.

# **Veiwing Packet Captures on a SPAN Port**
To view packets that are mirrored on the SPAN port on one of the switches you will need a packet capturing software. [Wireshark](https://www.wireshark.org/) has been tested on all of the SPAN ports and is known to work. Now all you need to do is connect an ethernet cable to the correct switchport on networking cart that corresponds to the SPAN port on the [Netowrk Diagram](files/Draft_Design.pdf). Then you can just run your packet capture software on the correct corresponding ethernet device on your computer and you should see all of the traffic that the SPAN has been configured to mirror.