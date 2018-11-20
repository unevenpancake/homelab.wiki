# Lab 1: Create a Vagrant Box
## Installing Vagrant
https://www.vagrantup.com/downloads.html  
Most of Hashicorp's product are static binaries you have to place in your path or use the full path to run it.  Vagrant is a little different; it comes wrapped in an installer (MSI for Windows, RPM for Enterprise Linux, etc) that will both install Vagrant and put it in your path.

1.  Create a Vagrantfile: `vagrant init centos/7`.
2.  Bring the environment up: `vagrant up`

## Vagrant SSH Config
Vagrant has an `vagrant ssh-config` command that will build a temporary SSH config that most SSH based programs can digest.  Unfortunately, it writes this to STDOUT whereas most programs are looking to read a file.  I've tried using [process substitution](http://tldp.org/LDP/abs/html/process-sub.html) `<(vagrant ssh-config)` and [named pipes](https://www.linuxjournal.com/article/2156) `mkfifo sshconfig; vagrant ssh-config > sshconfig`, but process substitution does not meet the requirements of a "real" file and the named pipe is a cool thought, but gets finicky as you switch between environments.  The easiest solution is just to run `vagrant ssh-config > sshconfig` in the same directory that you placed your Vagrantfile, then `ssh default -F /your/Vagrantfile/dir/sshconfig`  The -F flag changes what SSH config file is being used, and 'default' is the config name of the first box typically.  In a multi-machine configuration, the machines will all have their own names.

#### SSH Config File with SSH
`ssh default -F sshconfig`

#### SSH Config File with Ansible
`ansible -i default, all -m ping --ssh-common-args '-F sshconfig'`  
Ansible has both common-args and extra-args; the former is for all SSH tools that Ansible uses (SSH,SFTP,SCP) and that latter allows independent targeting of each tool in case there are arguments for SSH or SFTP only.

#### Sample Output of vagrant ssh-config
```
Host default
  HostName 192.168.121.250
  User vagrant
  Port 22
  UserKnownHostsFile /dev/null
  StrictHostKeyChecking no
  PasswordAuthentication no
  IdentityFile /home/eightbitdino/homelab/.vagrant/machines/default/libvirt/private_key
  IdentitiesOnly yes
  LogLevel FATAL
```