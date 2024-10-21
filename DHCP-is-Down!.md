**Lab**
-
The DHCP server had a catastrophic failure, having been stolen from the server room!

User workstation is unable to login to the domain.  Alice, the CIO, is very concerned and she needs it taken care of ASAP TODAY!!

Alice wants the DHCP deployed now on the Windows Member Server, and it needs to work exactly the same way as the old DHCP server.

**In this lab, we have to reconfigure our workstations to make the FS01 server be the provider of our DHCP**

****
Starting with adding new roles and features through the *Add New Roles and Features* tab on **Manage** in Server Manager (You will need to do this two times)

**The first time, you need to add DHCP to the FS01 Server**

Server Selection: **fs01**
Server Roles: **DHCP**
Install

**The second time, you need to add DHCP Server Tools to the ad02 Server**

Server Selection: **ad02**
Features: *Remote Server Administration Tools*  >  *Role Administration Tools*  >  **DHCP Server Tools**
Install

****
Next, you need to go onto the new DHCP tab in Server Manager and right click on the fs01 server

Click **DHCP Manager**

**In DHCP Manager, you will need to add a new scope in the IPv4 section**

Right Click **IPv4**                                                                                            
Select "New Scope"                                                                                              
Name: name it whatever i don't really care                                                                      

Start IP address: **10.0.5.150**                                                                                  
End IP address: **10.0.5.175**                                                                                 
Length: **24**                                                                                                  
Subnet Mask: **255.255.255.0**                                                                                 

Skip the *Add Exclusions and Delay* section

Lease Duration: **1 Day**

Configure these DHCP options now

Router (Default Gateway): **10.0.5.2**

Domain Name: **firstname.local** (should already be set)                                                       
IP Address: **10.0.5.6** (should already be set)

Skip the *WINS Servers* tab

Click "Yes, I want to activate the scope now"

# End