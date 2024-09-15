# Lab Summary

**Setting up the dhcp01 workstation** - Setting the network settings, adding a user

**Testing with the wks01 Workstation** - Testing connection to dhcp01 workstation

****

# Setting up the dhcp01 workstation

The first part of this lab was spent setting up the dhcp01 workstation. I set the network adapter to the LAN and powered it on. After, I typed in the "nmtui" command to open the network settings. I navigated to the the only network that was there and went to the IPv4 header. After switching it from automatic to manual, I set all the configs. The IP address was **10.0.5.3/24**, the gateway was **10.0.5.2**, the DNS was **10.0.5.5**, and the Search Domain was **michael.local**. After, I went back to the menu of the network settings, this time scrolling down the the hostname settings and changed the hostname to **dhcp01-michael**. After doing all of that, I went back into the shell and did the "adduser" command to add a new user, which was set under my name. I then exited and relogged back in, this time under that new user

****

# Testing with the wks01 workstation

Once I finished setting up dhcp01, I went to do the deliverables alongside the rest of the lab since some of the deliverables were needed to be taken as the lab progresses. The only problem was that none of the commands were working on the wks01 workstation side and I was not able to get a lot of the deliverables done

****
| Linux Directories | |
|-|-|
|/bin| Contains essential binary commands |
|/etc| Contains system-wide configuration files and scripts |
|/home| Contains user personal files and settings/data |
|/var| Contains variable data |
|/usr| Contains user-related programs and data |


| Commands | |
|-|-|
|cd| Changes the directory |
|mkdir| creates directories|
|cat| Displays file contents ("cat /etc/passwd")|
|useradd| makes a new user account|
|nmtui| Brings you to the network settings menu|
|sudo|Allows you to run a single command as the superuser|
|sudo -i| makes you the superuser by opening a new interactive login shell with all the priviliges|
|man| Displays all the info about specific commands or functions|
|grep| Searches for specific words or files|

"cat /etc/passwd | grep michael" would be used to search for the word "michael" in the /etc/passwd directory area