# Overview

This document will describe procedures for transferring files to and from Trixie.

**Important Note:** Before proceeding with this configuration, please ensure that you have performed the [[external access setup | External Access Setup]] and [[advanced configuration | External Access Advanced Configuration]] procedures.

# Mac OSX / Linux

To copy a file to the Trixie server, please use the **scp** command. Please note that for external collaborators, the use of this method requires that your system be configured as detailed in the [[advanced configuration document | External Access Advanced Configuration]] in order to provide a direct link between your local machine and the Trixie server.

The following command will copy the file ```test.txt``` from John Doe’s local machine to his **admin.john.doe** account on Trixie. Please note that using **trixie** as the hostname will only work if you have configured SSH to use **ProxyJump** as detailed in the [[advanced configuration document | External Access Advanced Configuration]].

```scp test.txt trixie:/home/admin.john.doe```

To copy a file from Trixie to your local machine, you basically reverse the arguments to the **scp** command.

```scp trixie:/home/admin.john.doe/test.txt test.txt```

To copy an entire directory instead of just a file, please use the **–r** option (for recursive) to the **scp** command.

```scp –r myWorkFilesDir trixie:/home/admin.john.doe```

# Windows
To copy a file to the Trixie server, please use the **pscp** command. 

For non-NRC users, please note that the use of this method requires that you have two Putty profiles defined.

1. A profile for the bastion server
1. A profile for the Trixie server

## Bastion Server Profile

The bastion server profile was likely created during the setup configuration for your external access to Trixie. If not, then please see the [[initialize SSH connection section | External Access Setup#initialize-ssh-connection-with-windows]] for detailed instructions on creating a profile for the bastion server.

## Trixie Server Profile

Follow the procedure below to create the Trixie server profile.

Under **Session**

1. Set **Host Name (or IP address)**: *<admin.firstname.lastname><span>@</span>trixie.res.nrc.gc.ca*
1. Set **Port**: *22*
1. Add a name for **Saved Sessions** – perhaps *Trixie-pscp*
    
   [[/images/trixie-pscp-putty-1.png]]
    
4. Click **Save**

Once you have the profiles created and saved, please follow the procedure below to run the **pscp** command.

1. Load the *Bastion* profile and click **Open**
1. Login to the bastion server and leave the window open
1. Open a **Command Prompt** window
1. Use the **pscp** command in the **Command Prompt** window to copy files to or from the trixie server using the *Trixie-pscp* putty profile
        
   1. Copy the file ```test.txt``` from John Doe’s local machine to his **admin.john.doe** account on trixie
        
      ```pscp test.txt Trixie-pscp:/home/admin.john.doe```
        
   1. To copy a file from trixie to your local machine, you basically reverse the arguments to the **pscp** command

      ```pscp Trixie-pscp:/home/admin.john.doe/test.txt test.txt ```
        
   1. To copy an entire directory instead of just a file, please use the **–r** option (for recursive) to the **pscp** command
        
      ```pscp –r myWorkFilesDir Trixie-pscp:/home/admin.john.doe```

# Copy Files to a Project Folder

Shared project work and files should be placed in the shared project location under the following folder hierarchy

```/gpfs/projects/<project-group>/```

Where **project-group** is the name of your project group – for example, **AI4D** or **COVID**.

To copy files to a project folder you should create a folder under the project directory and then copy files from your home directory to the new folder. In the example below user **John Doe** will copy two dataset files to the **AI4D/bio-01** project folder.

1. Change directory to the project folder

      ```cd /gpfs/projects/AI4D/bio-01```
    
1. Create the new folder using a unique name, perhaps your last name and first initial

      ```mkdir doej```
    
1. Change back to your home directory

      ```cd```
    
1. Copy the files to your new project directory

       ```cp dataset1.dat dataset2.dat /gpfs/projects/AI4D/bio-01/doej```

# Related Topics
[[External Access Setup]]

[[External Access Advanced Configuration]]
