# Collegiate Cyber Defense Competition Preparation 
## Lesson 1: Virtual Machines
## Goal: Install a Virtual Machine (VM) platform and explain the positives and negatives of using a VM over real hardware.

___

## Purpose
Virtual Machines are important. Organizations use them to run their servers, test development, analyze malware, and more. While CCDC does not directly require knowledge of VMs, they are used for development operations (what you may hear as “DevOps”). We can share a computer’s resources with a new operating system running completely different processes. 

Maybe we want to see if our C++ file can be compiled on both a Windows and Linux operating system, but we don’t want to go out of our way of getting new hardware. Maybe we want to run multiple servers to provide load balancing, but don’t necessarily want to get many computers to do this.

Other concepts, such as containers and Docker can serve a similar service, providing a platform to run software without needing actual hardware. Docker is another important DevOps concept we will touch on in the future.

VMs are the best way for us to prepare for CCDC, giving us access to any operating system and service we need.

___

## Installation
Oracle Corporation provides a free Virtual Machine (VM) platform known as VirtualBox. Other software exists, but requires signing up or are generally slightly more difficult to install.

Based on your course work, you may have installed this already. Courses such as Operating Systems and Cyber Operations require this. Linux Fundamentals may have had you download a different, but also acceptable VM platform.

https://www.oracle.com/virtualization/technologies/vm/downloads/virtualbox-downloads.html



Select the most recent installer for your operating system. Follow the installation wizard until you reach the home screen.

___

## Debian 13
The first VM we’ll have you install is the Debian flavor of Linux. There are many operating systems and Linux flavors used in CCDC, but this is one we will be starting with. The link below goes to Debian 13’s download. The extension type of the file is ‘.iso’, which is usually what a VM will be created with.

https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/

Once the ISO is downloaded, click “New” within VirtualBox’s home menu. The name is up to you, but make sure the ISO image is the one we just finished downloading.


Next, click the drop down for “Unattended Install” and put in a username and password you will remember. An easy one to remember is “user” with password “Pa$$w0rd”. I personally use “Pa$$w0rd” for all my important accounts regardless. First name works as well for username. The name ”admin” will have the system prompt you to change it upon booting up.

The hostname needs to be a valid option, it is likely the same as the VMs name meaning it may need to be changed.

Click “Finish”, and you should be all set for the best operating system ever, Debian (after some more installation on boot).

___

## Homework
Congrats! You put in the effort to install a new Virtual Machine!

Now, your task is to learn more about Linux, specifically Debian 13. There is a free website, “TryHackMe” which offers a free Linux Fundamentals course. It will give you a brief introduction to the Linux OS. There may be a Cyber@Stout specific event teaching Linux fundamentals as well.

___

## Questions
Why would an organization use a Virtual Machine?


Why would we want to use a Virtual Machine for CCDC?


What are some Linux commands you can do?
Beginners: Aim for at least 3 commands you can execute.
