# Lab Summary

**Setting up PuTTy** - Setting up PuTTy in ad01 workstation, setting it ip to dhcp01 workstation

****
# Setting up PuTTy

I spent this part of the lab downloading and setting up an installation called PuTTy. After installing it on ad01 and setting it up, I went in and installed DHCP on it. I then set the subnet mask in the dhcpd configuration settings and got it set up to where I was able to use the dhcp01 workstation inside of the ad01 workstation. After that, I went onto the wks01 workstation and set the ethernet settings to "Obtain Automatically" so it would have connected to the DHCP

After that, I got the deliverables done

****

# Commands

|Commands||
|-|-|
|"systemctl status dhcp"|checks on the status of the server|
|"journalctl -u dhcpd"| displays the logs on the dhcp server|