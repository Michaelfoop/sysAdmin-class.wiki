# Lab Summary

**Setting up the dhcp01 workstation** - Setting the network settings, adding a user

**Testing with the wks01 Workstation** - Testing connection to dhcp01 workstation

****

# Setting up the dhcp01 workstation

The first part of this lab was spent setting up the dhcp01 workstation. I set the network adapter to the LAN and powered it on. After, I typed in the "nmtui" command to open the network settings. I navigated to the the only network that was there and went to the IPv4 header. After switching it from automatic to manual, I set all the configs. The IP address was **10.0.5.3/24**, the gateway was **10.0.5.2**, the DNS was **10.0.5.5**, and the Search Domain was **michael.local** 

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
