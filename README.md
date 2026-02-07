# roboshop-bash
05/11

Linux distribution is software that contains the Linux kernel plus pre-installed software and configuration.
How this fits with AMI

AMI contains a Linux distribution already installed
Plus disk snapshot + metadata
When EC2 boots, that Linux distro starts immediately
------------------------------------------------------------------------------------------------------------------
Kernel = engine
Distribution = engine + car parts
AMI = photo of that fully built car
EC2 instance = car driving on the road


Linux kernel = software that manages hardware resources; 
RHEL = full operating system (software) built on the Linux kernel that lets you create files, directories, and run programs.


Linux is a software which manages the ec2 resource vcpu's
RHEL is a software where to create file paths
AMI is an amazon machine interface : linux kernel + RHEL + disk snapshot + metadata(these all are contains ami id)
based on this AMI id ec2 instances are created.
ec2 instance contains OS(linux kernel + RHEL)
