# Lab
## Setup
After changing the wiring from wan to lan, open the new Ubuntu box. We will edit the /etc/netplan/00-installer-config.yaml file by changing to the following:

![image](https://github.com/Timothy-Champlain/SYS265-01/assets/115021814/b2f7b801-38d3-4d6f-9c6a-f3e73c7645c7)

Run sudo netplan apply, and you should be connected. Now, we need to change our hostname. run sudo vi /etc/hostname and change ubuntu to docker01-yourname. Next run sudo vi /etc/hosts, and change anywhere that says ubuntu to docker01-yourname. Now, we must edit the file /etc/cloud/cloud.cfg. We will need to change the setting preserve_hostname from false to true. We will need to reboot the machine for the changes to take effect. Before we do this, we should create a named user. We will do this with `sudo adduser (name)` and `sudo usermod -aG sudo (name)`. A you will be asked to make a password during this process. Now reboot. (Note that at this point, I was receiving `Temporary failure in name resolution` errors when pinging my boxes by name. Solution addressed in the issues section. Nslookup was successful though, and I was able to ssh from management)

## Install Docker
Docker Installation instructions can be found [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04). We also will need to install docker compose from [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04). To pull an image, invoke it in a container, run a command, and delete the container, we would run `docker run --rm archlinux:latest /bin/echo "(write a message here)"`. We can see the downloaded images with `docker images`. Running the docker ps command will show us our containers. Under image, you will see two numbers followed by /tcp. The number on the left is the port we can use to access this from the outside. In a browser, go to 10.0.5.12:12345 (the 12345 is an example port). To stop a container, we run docker stop (container name). 

## Issues
When running sudo netplan apply, I got a warning that gateway4 is depreciated. Additionally, when attempting to ping boxes by name, I received the error `Temporary failure in name resolution`. I was able to nslookup the boxes just fine, and ping champlain.edu. The problem was with my netplan config file. The missing line was `search: [timothy.local]`