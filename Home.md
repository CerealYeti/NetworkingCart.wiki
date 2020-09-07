Welcome to the NetworkingCart wiki!

# **Factory Reset**
Create a serial connection between your computer and the CLI of the switch or router using a USB to RJ45 adapter. 
## No Password Switch Reset
`switchName>enable`  
`switchName#erase startup-config`  
`switchName#del flash:vlan.dat`  
`switchName#reload`

## Password Protected Switch Reset
After connecting to switch, right after you turn on the switches and the lights are first turning on, hold down the mode button on the switch that is password protected and hold it down until the light turns off. After the button is released it will flash green again and the restart process will begin. Once again enter enable mode on the switch
`Switch;flash_init`  
`Switch;del flash:config.text`  
`Switch;del flash:vlan.dat`  
`Switch;boot`  

## Router Reset

# **The Network**

# **How to Connect**