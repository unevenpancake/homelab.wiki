# Lab 1: Create a Vagrant Box
## Installing Vagrant
https://www.vagrantup.com/downloads.html  
Most of Hashicorp's product are static binaries you have to place in your path or use the full path to run it.  Vagrant is a little different; it comes wrapped in an installer (MSI for Windows, RPM for Enterprise Linux, etc) that will both install Vagrant and put it in your path.

1.  Create a Vagrantfile: `vagrant init centos/7`.
2.  Bring the environment up: `vagrant up`