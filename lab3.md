```
#Set an environment variable with your API key from Packet
export PACKET_API_TOKEN=$PACKET_API_TOKEN 

#Build a Packet host via Ansible
ansible-playbook packet.yml -u root -e binary=true
```
You may have to `pip install packet-python` (https://docs.ansible.com/ansible/2.7/scenario_guides/guide_packet.html).  As Ansible has been rolling toward being rebased on Python 3 instead of Python 2, you may have to use `pip3 install packet-python`.