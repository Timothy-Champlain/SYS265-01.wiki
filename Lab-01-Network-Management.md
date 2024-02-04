### Setup snmp
To start with, we will need to set up web01. Following the instructions on how to set up a centos machine from the previous lab, we will give it the IP 10.0.5.200/24, and name it web01-timothy. On our wks machine, we will navigate to our pfsense page, navigate to services/snmp, and enable snmp daemon. Polling port will be 161, contact will be Timothy Price, and community string will be SYS265. We will likewise bind the interfaces on the LAN. Next in the top right, there will be a red restart button. 

### Install snmp tools
After this we will go to nmon01 (ensuring it is connected to LAN). Our IP for this machine will be 10.0.5.11/24, and do all the other setup stuff. From here we will mostly be remote managing this box from mgmt01. On out management box, we will remote into nmon01 using the command `ssh timothy@nmon01-timothy`. Here, we will install net-snmp-utils with sudo yum install. To make sure this works, we will run `snmpwalk -Os -c SYS265 -v2c fw01-timothy system`. Feel free to nslookup the firewall to make sure the hostname is right. 

### Install snmp server
Next, we will remote into web01 and run a yum install for both net-snmp-utils and net-snmp. Do not try this from web01 itself, it will not work. run cd /etc/snmp, and send an ls command (from here on out everything needs sudo). We will copy the config file with `cp snmpd.conf snmpd.conf.backup`, and empty the original file with `truncate -s 0 snmpd.conf`. Next we will open the file and edit it with vi (there are issues with nano). Write in the file 

`com2sec myNetwork 10.0.5.0/24 SYS 265

group myROGroup v2c myNetwork

view all included .1 80

access myROGroup "" any noauth exact all none none`