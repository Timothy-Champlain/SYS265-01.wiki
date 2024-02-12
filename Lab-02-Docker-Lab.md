# Lab
## Setup
After changing the wiring from wan to lan, open the new Ubuntu box. We will edit the /etc/netplan/00-installer-config.yaml file by changing dhcp to false, and adding the columns `addresses: [10.0.5.12/24]`, `routes:`, `to: default`, `via: 10.0.5.2`, `nameservers:`, and `addresses: [10.0.5.2]`. Run sudo netplan apply, and you should be connected. Now, we need to change our hostname. run sudo vi /etc/hostname and change ubuntu to docker01-yourname. Next run sudo vi /etc/hosts, and change anywhere that says ubuntu to docker01-yourname. We will need to reboot the machine for the changes to take effect. 

 Now, we must edit the file /etc/cloud/cloud.cfg. 