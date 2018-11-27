1. Change directory into homelab/packer
2. `packer build -var-file centos7.json -only virtualbox-iso -force centos.json`
This will run just the virtualbox builder (there are four builders in this repo: virtualbox-iso, vmware-iso, libvirt, and parallels-

There are better ways to do this (automated certs and such), but this gets the job done as we are rapidly constructing and destroying cloud resources  
`ssh -oUserKnownHostsFile=/dev/null -oStrictHostKeyChecking=no root@147.75.194.155`