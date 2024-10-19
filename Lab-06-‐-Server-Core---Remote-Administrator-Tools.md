# Lab Summary

**Setting up FS01 workstation** Setting up and configuring the new FS01 workstation

**Connecting to FS01 through AD02** Setting up a new group, new users, connecting to FS01 through AD02

****

# Setting up the FS01 Workstation

I started with switching the adapter on the FS01 settings to the LAN. Then, I logged into FS01 and set all the network settings as well as the new hostname and also joined it with the **michael.local** domain. After that I relogged back into the workstation under the adm login and then got the first deliverable done

****

# Connecting to Sales-Users through AD02

After starting up AD02, I went into server manager and added a new feature called *File Server Resource Manager Tools* and also added a new **FS01** server to *All Servers*. I was able to get the nexxt deliverable done after this. Then, I went into **Active Directory Users and Computers** and made a new OU structure in the **Groups** OU and called this new global security group **Sales-Users**. I also created two new users called *Alice1* and *Bob1* because I already had 2 dummy users named *Alice* and *Bob*, and then I added **Alice1** to **Sales-Users**. Next, I added a new server role called *File Server Resource Manager*.  After, I went back into **FS01** and ran the command ***netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes***, which would open the firewall for managing on the file server, and then I connected to **FS01** from **AD02** using *File Server Resource Manager* to test the command that I just ran moments ago. I was able to get the third deliverable done after this. Next, I set up a new share on server manager and put it under **FS01** and named it *Sales*. After, I set up the permissions and share options,  assigning *Sales-Users*  full control custom permissions and removed "everyone" from access to the share. After, I got the 4th deliverable done.

After all of that I researched how to create a group policy to map the S:\ drive to the *\\FS01\Sales* share for all users in the *Sales-Users* group and got that deliverable done too

****

|Commands||
|-|-|
|netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes|This command opens the firewall for managing (it was used on the FS01 server)|