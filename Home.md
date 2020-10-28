Welcome to the NetworkingCart wiki!

# **The Network**
A map of the networking cart can be found [here](files/Draft_Design.pdf "Network Design")
# **How to Connect**  
make sure wifi is turned off when using network!!!!!

### **DHCP disabled**
To connect to the cart when DCHP is not running we need to assign each machine a static ip address. To keep track of ip's if multiple machines are connected it is recommended to use [this](files/Network_Documentation.pdf) document.

You will first need to determine a valid ip address in the VLAN ip range. To determine this look at the ip ranges of the VLANs look at the network diagram [here](files/Draft_Design.pdf). The default gateway for the VLAN will always be the first address in the range so if you have a network at ```10.254.252.224/27```, the default gateway will be ```10.254.252.225```. You can also use something like [IpCalc](http://www.http://jodies.de/ipcalc) if you are unsure what ip's are in the range and what the subnet mask is.

Now to connect to the cart. Go into the network settings of whatever machine you are using.

For Windows, this would be ```Control Panel->Network and Sharing Center->Change Adapter Settings```, then right clicking the appropriate device and selecting ```Properties->IPv4```. Here you can now assign yourself a static ip, subnet mask, and default gateway for the VLAN.

For Linux, every distribution is a little different because they use different network managers, but the principle remains the same. Go into network settings, edit the correct device and assign yourself a static ip.

### **DHCP Enabled**
If DHCP is enabled then....