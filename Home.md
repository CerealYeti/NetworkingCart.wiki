Welcome to the NetworkingCart wiki!

# **Factory Reset**
For all the resets, the switches and routers will be accessed via the serial port on your computer and the CLI on the switch/router using a USB to RJ45 adapter. 
## No Password Switch Reset  
Assuming that the switch is not password protected and you have access to it, once you have established the serial connection type the following:  
`switchName>enable`  
`switchName#erase startup-config`  
`switchName#del flash:vlan.dat`  
`switchName#reload`  
You can then choose to enter the initial setup dialog, we didn't.

## Password Protected Switch Reset
If the switch is password protected and you don't have access to it then do the following then after connecting to switch, right after you turn on the switches and the lights are first turning on, hold down the mode button on the switch that is password protected and hold it down until the light turns off. After the button is released it will flash green again and the restart process will begin. type the following:
`Switch;flash_init`  
`Switch;del flash:config.text`  
`Switch;del flash:vlan.dat`  
`Switch;boot`  
You can then choose to enter the initial setup dialog, we didn't.

[Here](https://supertechman.com.au/restore-cisco-2960-series-switch-to-factory-default/) is a guide to resetting the Cisco 2960 series switch which also works for the 3560 series.

## Router Reset
Assuming that the router is not password protected and you have access to it, once you have established the serial connection type the following:  
`routerName>enable`  
`routerName#write erase`  
`rotuerName#reload`  
you can then choose to enter the initial setup dialog, we didn't. But we did use the autoinstall setup. 

More info on resetting cisco routers can be found [here](https://dcloud-cms.cisco.com/help/reset-router)

# **The Network**

# **How to Connect**