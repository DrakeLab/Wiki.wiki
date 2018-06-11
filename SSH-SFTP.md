Page Editor: [@e3bo](https://github.com/e3bo)  
To request edits to this page, open an issue, and tag @e3bo
***

SSH stands for Secure Shell, a communication protocol, and SFTP stands for SSH File Transfer Protocol. We typically use SSH to maintain remote sessions on high-performance computers from laptops and personal workstations connected by the network. We use SFTP to send files to and from such computers over the network.

# Connecting to an SSH server

An SSH server is running on several of the shared computers in the Drake Lab. The following table contains the IP addresses and ports needed to connect, as well as a summary of the hardware on each system.

| computer name | location | IP address    | SSH port |memory | # cores | CPU GHz | Graphics card |
|---------------|----------|-------|---|---|---|---|---|
|   OSE-WS191   |  141 (post doc office) | 172.18.244.86 | 22 | 188G | 32 | 2.1 | ATI Mobility Radeon HD 5430 |
|  OSE-WS148    |  145 (small room off of lab 144) | 172.18.244.88 |9922 | 188G | 24 | 3.47 | ATI Mobility Radeon HD 5430 |
| OSE-4094 | 151A (Drake Lab conference room) |  172.18.244.94   | 22 | 3.8G | 2 | 0.8 | Intel 3rd Gen Core processor Graphics Controller |

The computer in the conference room is not recommended for intensive jobs. It runs a server so that files may be easily sent to it for viewing during meetings.




## From Windows

Windows users may connect to SSH servers 

# Setting up an SSH server on a Linux system

To be able to "SSH into" a computer, it must have an SSH server running on it. Installing such a server is easy on Ubuntu, which is the specific type of Linux found on most HPC systems in the Drake lab. The basic instructions are in the Ubuntu wiki [here](https://help.ubuntu.com/community/SSH/OpenSSH/Configuring). Please give careful consideration to increasing the security above default levels. In particular, disabling password authentication and instead using [SSH Keys](https://help.ubuntu.com/community/SSH/OpenSSH/Keys) is highly recommended. Setting up SSH keys, and many other administrative tasks, is easier when each user of the machine has their own user account. Creating such accounts can be done in about a minute with the [adduser command](https://help.ubuntu.com/community/AddUsersHowto). On a multi-user system, SSH access for each user can be controlled by whether the user's public keys is placed on a line of the file `.ssh/authorized_keys` within the user's home directory.  

Have you set up an SSH server but are unable to connect from other computers? Make sure the firewall is configured to let SSH traffic in. [Here's](https://help.ubuntu.com/community/UFW) a guide to describing one way to do it.

If you've never used a terminal or a text editor before, this task may be a bit overwhelming for you. 
It may be a good idea to ask IT staff members or more experienced people you know for help.

 

Note to self: remember to include tips for getting additional help, using documentation