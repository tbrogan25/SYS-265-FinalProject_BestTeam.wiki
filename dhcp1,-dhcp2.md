# Summary
The following configuration is for two CentOS 7 DHCP servers, named dhcp1 and dhcp2. 

## Basic Setup
I configured networking on DHCP1 and DHCP2 via NMTUI, giving them the IP addresses of 172.16.1.10. and 172.16.1.11 respectively. I also gave each of them a local admin account, bestteam. After changing the hostname and ensuring that DNS records were set, I tested the connectivity and found that I had full connectivity.

## DHCP Basics
These steps were taken on both DHCP1 and DHCP2.

* Install DHCP: `sudo yum install dhcp`
* Enable DHCP: `sudo systemctl enable dhcpd`
* Open DHCP firewall ports: `sudo firewall-cmd --add-service=dhcp --permanent`
* Open peer communication firewall ports: `sudo firewall-cmd --add-port 647/tcp --permanent`
* Reload the firewall: `sudo systemctl reload firewalld`

## DHCP1 DHCPD Configuration
Here is a link to the configuration file: [DHCP1 Configuration](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/blob/253b019064ec773fe4ac1ab12a05a25615716fcc/configFiles/dhcpConfigs/dhcp1-dhcpd.conf)

