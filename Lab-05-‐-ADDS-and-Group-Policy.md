# Lab Summary

**Adding to AD02** - Adding users and a group, Editing Group Policy, Nuking trash can

**WKS01 workstation** - Logging in as Alice, looking through account

****

# Adding to AD02

I started with going into the ad02 workstation and opening **Active Directory Users and Computers**. I made a new organizational unit called **SYS255** and added 3 new folders in that group. I then made 3 new users, **Alice**, **Bob**, and **Charlie**, and made a new group which only Bob and Alice have access to. 

After that I opened Group Policy Manager in Tools tab and created a new GPO off of SYS255. I added the group I made earlier to it as well as Domain Computers and removed authenticated users. I then went into the delegation tab and clicked on **Deny** on **Apply Group Policy**. After, I went into the edit tab of **sys255-desktop** and went through the **User Configuration** policies and went into **Desktop**, where I enabled **Remove Recycle Bin icon from desktop**

****
|Commands||
|-|-|
|||

****
# Prep for Next Week Assessment