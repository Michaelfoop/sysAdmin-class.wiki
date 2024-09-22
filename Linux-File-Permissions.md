# Summary

**This lab taught me how to edit users and directories in Linux**

I made 3 new users, fred, bob, and Alice with the "useradd" command, and also made 2 groups, marketing and management, with the "mkdir" command. 

I added each user to their respective group with the "usermod" command

I made 2 files, "newproducts.txt" and "bobreviews.txt" and placed the newproducts one in marketing group with the command "mv newproducts.txt /marketing" and the bobreviews one in the management group with the command "mv bobreviews.txt /management"

After that, I gave Fred the read and write permissions with the command "setfacl -m u:fred:rw /marketing/newproducts.txt" and gave Bob the reading permission only with the command "setfacl -m u:bob:r /marketing/newproducts.txt"

I gave Alice all permissions with the command "setfacl -m u:alice:rwx /management/bobreviews.txt"


I also used the "chgrp" command to change the group of the filenames at one point, but this one wasn't really necessary

****

# Commands

|Commands | |
|-|-|
|chown |changes the ownership of a file or directory |
|chgrp |changes the group ownership of a file or directory |
|chmod |changes the permissions of a file or directory |
|setfacl |Sets ACLs (Access Control Lists) on a file or directory, or gives users read, write, and/or execute permissions |
|getfacl |Retireves and displays the current ACLs of a file or directory to see specific permissions for users or groups |
|mkdir |Creates a new directory |
|nano |Opens a simple text editor, commonly used for editing files |
|su |Switches to another user or the superuser (root), with their respective permissions |
|usermod |Modifies a user's account, including adding the user to groups, changing their shell, or updating account details |