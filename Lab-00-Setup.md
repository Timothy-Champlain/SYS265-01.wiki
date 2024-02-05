## General Lab
Refer here for general notes: https://github.com/Timothy-Champlain/SYS-255--SEC-260/wiki/SYS255-Lab01

## Commands
Start powershell will launch powershell from command line

## Issues
APIPA (169.254.x.x) prevents sconfig from changing network, have to change it through settings

Make sure after adding mgmt-01 to the domain, log into administrator@(name).local

PTR records not showing up in Get-DnsServerResource Record. Solution was to change -zonename to 5.0.10.in-addr.arpa