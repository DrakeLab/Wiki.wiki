Page Editor: [@e3bo](https://github.com/e3bo)  
To request edits to this page, open an issue, and tag @e3bo
***

SSH stands for Secure Shell, a communication protocol, and SFTP stands for SSH File Transfer Protocol. We typically use SSH to maintain remote sessions on high-performance computers from laptops and personal workstations connected by the network. We use SFTP to send files to and from such computers over the network.

# Setting up an SSH server on a Linux system

To be able to "SSH into" a computer, it must have an SSH server running on it. Installing such a server is easy on Ubuntu, which is the specific type of Linux found on most HPC systems in the Drake lab. The basic instructions are in the Ubuntu wiki [here](https://help.ubuntu.com/community/SSH/OpenSSH/Configuring). Please give careful consideration to increasing the security above default levels. In particular, disabling password authentication and instead using [SSH Keys](https://help.ubuntu.com/community/SSH/OpenSSH/Keys) is highly recommended. If you're not interested in doing this installation and configuration yourself, or you're worried that you will break something, it may be appropriate to ask IT staff members for help.

Common pitfall: Have you set up an SSH server but are unable to connect from other computers? Make sure the firewall is configured to let SSH traffic in. [Here's](https://help.ubuntu.com/community/UFW) a guide to one interface to the firewall used on some computers.



 

Note to self: remember to include tips for getting additional help, using documentation