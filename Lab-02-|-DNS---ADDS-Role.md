# Lab Summary

**Setting up the ad02 workstation** - Setting up the ad02 workstation and the domain, setting the IP config, installing ADDS role through the server manager

**Adding to the ad02 workstation** - Adding the DNS and reverse DNS records and 2 new domain user accounts

**Working on the wks01 workstation** - Changing the preferred DNS server to the ad02 workstation's IP address, joining the wks01 workstation to the new domain
****

# Setting up the ad02 workstation

I spent the first part of the lab setting up my ad02 workstation. I went into the Ethernet adapter settings and opened the IPv4 properties. I set the IP address to 10.0.5.5, the subnet mask to 255.255.255.0, and then both the gateway and preferred DNS server to 10.0.5.2. After that, I opened server manager and went to the manage tab to "Add Roles and Features". I went through the "select server roles" process and picked the Active Directory Domain Services option. After installing it, I configured the server to be the primary domain controller for the domain, which is "michael.local", by clicking the "promote this server to a domain controller" button. After doing all of that, I installed it and rebooted the workstation. The preferred DNS server was now 127.0.0.1.

# Adding to the ad02 workstation

Once I finished setting up the domain, I opened the DNS manager from Server Manager context menu. I went to the michael.local folder and added a "New Host". I called this new host "fw01-michael". I then went to the Reverse Lookup Zone folder and added a "New Zone" and set its IP to "10.0.5.". After adding those, I went into the "AD DS" menu on Server Manager and went into "Active Directory Users and Computers". In the Domain's user folder, I added 2 new users. The first one was "michael.mehl-adm" and the second was "michael.mehl" the adm user was the domain administrator user and the second one was a non-privileged account. I will be using these 2 accounts to login instead of the local accounts.

# Working on the wks01 workstation

After finishing up all the work needed done on the ad02 workstation, I opened up the wks01 workstation and set its preferred DNS server IP to 10.0.5.5. Once I set all that up, I was able to nslookup both fw01 and ad02 workstations. Once I messed around in powershell, I went into the system menu of the control panel and joined the wks01 workstation to the new domain. After a quick reboot. 


After I finished with that, I went back and got the deliverables done

****
| Commands | |
|-|-|
|nslookup| Looks up both the server and the ip address of a specific address|
|whoami| shows the name of the workstation|
|hostname| displays the host name portion of a computer's full name|

