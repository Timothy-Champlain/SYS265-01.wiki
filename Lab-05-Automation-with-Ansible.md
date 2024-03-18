# The Lab
## Speedrun Strats
Right off the bat, we need to configure our three new machines. Change them all to LAN, take a snapshot and go. Nmtui, edit a connection, manual IPv4, show, addresses (10.0.5.91/24 for ansible01, 10.0.5.92/24 for ansible02), firewall ip for the gateway (10.0.5.2), AD box for your DNS servers (10.0.5.5), timothy.local in search domains, ok, back, set system hostname, ansible01-timothy or ansible02-timothy, ok, quit, systemctl restart network (on 02, NetworkManager), ifconfig, go into mgmt, add the stuff into DNS manager like in [here](https://github.com/Timothy-Champlain/SYS-255--SEC-260/wiki/SYS255-Lab02), refresh the reverse lookup zone addr.arpa folder. For controller01, do the stuff [here](https://github.com/Timothy-Champlain/SYS265-01/wiki/Lab-02-Docker-Lab). Make sure in controller you make a named user for yourself, and a deployer. On the ansible boxes, make just deployer with the same password. 
## Install and set up ansible
Next, as the root user, we need to install ansible. Run `sudo apt install ansible sshpass python3-paramiko`. Once it finishes installing, go ahead and run ansible --version to make sure in installed. Now we need to make a file named `/etc/sudoers.d/sys265`, on all 3 boxes. It should read something like this:

![image](https://github.com/Timothy-Champlain/SYS265-01/assets/115021814/6ba6cabd-ffd0-429f-9c4a-ca56e0ff1c66)

This should let deployer elevate without a password. We need to now make an ssh key. Run ssh-keygen on deployer, use the default path, and write a secure password. I for one did not use password123. Next, we copy it over to our ansible machines with `ssh-copy-id -i ~./ssh/id_rsa.pub deployer@ansible01-timothy` (do this for ansible02 as well. Keep in mind that your keys may be in a different path so pay attention to the keygen command, and for god sake use the public key and not the private key). Now, by running `eval $(ssh-agent)` and `ssh-add -t 14400`, we can ssh to our ansible boxes without a password for the next 4 hours. In our controller box, make sure you are in your home/deployer directory, and make the directory ansible/roles. go into the ansible folder, and run `echo ansible01-timothy >> inventory.txt` (do the same command with ansible02 as well). Cat the file to make sure it's 2 lines with the two different hosts, and then run `ansible all -m ping -i inventory.txt`. Ideally, you should be pinging both hosts. We can also categorize the hosts by type. By adding a line between 01 and 02 in inventory.txt and adding on that line [webmin], we mark ansible02 as webmin, so when we run `ansible webmin -m ping -i inventory.txt`, we will only ping ansible02. 
## Ansible Galaxy (the Super Mario Galaxy 2 of ansible)
We will now install Ansible Galaxy on our centos machine (ansible02). Run `ansible-galaxy install bsmeding.webmin -p roles/`. If this webmin doesn't work, use a different one from [here](https://galaxy.ansible.com/ui/search/?keywords=webmin). The file should look like this (in roles change the semuadmin part to whatever webmin you used):

![image](https://github.com/Timothy-Champlain/SYS265-01/assets/115021814/97f994f1-f1e3-4a87-bf38-a806b31e323b)

Remember to use two spaces instead of tabs. Running `ansible-playbook -i inventory.txt roles/webmin.yml` should do a cool thing. 

# Issues
I wasn't able to do a passwordless ssh with rsa authentication. I have some guesses as to why. In a previous step, the `ssh-add -t 14400` command didn't give me output (in the example it asked for a password), so there's probably something missing there. I FORGOT TO MAKE THE SSH KEY

Passwordless elevation failed, I'd bet anything it's because I messed up the /etc/sudoers.d/sys265 file. In fact, I needed to make in on all 3 boxes not just controller.