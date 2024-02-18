# Lab
## Setup
After changing the wiring from wan to lan, open the new Ubuntu box. We will edit the /etc/netplan/00-installer-config.yaml file by changing dhcp to false, and adding the columns `addresses: [10.0.5.12/24]`, `routes:`, `- to: default`, `via: 10.0.5.2`, `nameservers:`, and `addresses: [10.0.5.2]`. Run sudo netplan apply, and you should be connected. Now, we need to change our hostname. run sudo vi /etc/hostname and change ubuntu to docker01-yourname. Next run sudo vi /etc/hosts, and change anywhere that says ubuntu to docker01-yourname. Now, we must edit the file /etc/cloud/cloud.cfg. We will need to change the setting preserve_hostname from false to true. We will need to reboot the machine for the changes to take effect. Before we do this, we should create a named user. We will do this with `sudo adduser (name)` and `sudo usermod -aG sudo (name)`. A you will be asked to make a password during this process. Now reboot. (Note that at this point, I was receiving `Temporary failure in name resolution` errors when pinging my boxes by name. Nslookup was successful though, and I was able to ssh from management)

## Install Docker
[Docker Installation instructions can be found here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04). 

## Issues
When running sudo netplan apply, I got a warning that gateway4 is depreciated. Additionally, when attempting to ping boxes by name, I received the error `Temporary failure in name resolution`. I was able to nslookup the boxes just fine, and ping champlain.edu. 