# Lab Summary

In this lab, I learned how to set up the LAN and WAN in the fw01 workstation, which included me giving both the LAN and WAN their own respective IP addresses and subnet masks. After that, I went into ws01 workstation and changed the workstation name to my name and also set up a connection to the fw01 LAN and WAN I had set before to be able to connect to the internet. I was able to browse champlain.edu from the workstation

**Setting up the fw01 workstation** - Setting up the interfaces/WAN and LAN

**Setting up the wks01 workstation** - Setting up the hostname, changing the IPv4 properties, setting up pfSense

****

# Setting up the fw01 workstation

Before powering on fw01, I sent into the settings of the workstation and changed the network adapters around, with network adapter 1 set to the WAN and network adapter 2 set to the LAN. After, I powered on the workstation and logged in. I entered the "Assign Interfaces" option and doubled checked the MAC addresses on em0 and em1 were correct and assigned em0 to WAN and em1 to LAN. After that, I set the interface IP addresses for both the WAN and LAN. The WAN's IP was assigned 10.0.17.1 and the gateway was assigned 10.0.17.2 and the LAN's IP address was assigned 10.0.5.2, both having a 24 bit subnet mask. 


# Setting up the wks01 Workstation

Before opening the wks01 workstation, I went into its settings and set the network adapter to the LAN. After powering it on, I went into the PC properties to change the hostname of the computer to "wks01-michael". I then opened the IPv4 properties and set the IP address, Subnet Mask, Gateway, and preferred DNS server. Once I was connected to fw01 through wks01, I opened chrome and typed in the fw01 LAN IP address, which brought me to the pfSense login page, and logged in using the default password found on the syllabus. I then set up the system wizard, setting the hostname, domain, Primary and secondary DNS's. After that, I was connected to the internet.

And then I got the deliverables done

****

|Commands||
|-|-|
|tracert|determines the route to a specific destination by sending packets|
|ping|Tests connectivity and status of a network by pinging a specific address|
|ipconfig|checks the configurations of the computer|
