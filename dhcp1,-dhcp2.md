# Summary
The following configuration is for two CentOS 7 DHCP servers, named dhcp1 and dhcp2. 

## Basic Setup
I configured networking on DHCP1 and DHCP2 via NMTUI, giving them the IP addresses of 172.16.1.10. and 172.16.1.11 respectively. I also gave each of them a local admin account, bestteam. After changing the hostname and ensuring that DNS records were set, I tested the connectivity and found that I had full connectivity.

## DHCP Basics
These steps were taken on both DHCP1 and DHCP2.

* Install DHCP: `sudo yum install dhcp`
* Enable DHCP: `sudo systemctl enable dhcpd`
* Start DHCP: `sudo systemctl start dhcpd`
* Open DHCP firewall ports: `sudo firewall-cmd --add-service=dhcp --permanent`
* Open peer communication firewall ports: `sudo firewall-cmd --add-port 647/tcp --permanent`
* Reload the firewall: `sudo systemctl reload firewalld`
* Update /etc/dhcp/dhcpd.conf with the necessary configurations (explained and linked in the next section)
* Reload the DHCPD service: `sudo systemctl reload dhcpd`

## DHCPD Configuration
Here are the configuration files: [DHCP1 Configuration](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/blob/253b019064ec773fe4ac1ab12a05a25615716fcc/configFiles/dhcpConfigs/dhcp1-dhcpd.conf) and [DHCP2 Configuration](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/blob/253b019064ec773fe4ac1ab12a05a25615716fcc/configFiles/dhcpConfigs/dhcp2-dhcpd.conf)

In short, the configuration file features two sections - the failover section and the lease section. While the lease section is the same on both devices, the failover section changes to reflect device IP, and whether or not the device is the primary controller. Additionally, the mclt and split options are only set on the primary controller. MCLT (maximum client lead time) is how long one DHCP server can extend a DHCP lease while the other server is down and cannot see the update. Split options specifies if the servers should load balance while both are up. I have enabled load balancing on our systems.

**DHCP1 Failover:**

![image](https://user-images.githubusercontent.com/112715413/229964440-13db7c1d-a0c9-4e40-b5a6-9c4b680e1421.png)

**DHCP2 Failover:**

![image](https://user-images.githubusercontent.com/112715413/229964347-2a9d40bc-ed67-41d9-a37d-e2f394ee56dc.png)

The lease section is typical for our environment. It specifies the domain name, DNS server address, default gateway address, and subnet mask. Additionally, it assigns an IP address between 172.16.1.100 and 172.16.1.150. It also directs the configuration to refer to the failover peer section for failover information.

**DHCPD Lease Information:**

![image](https://user-images.githubusercontent.com/112715413/229964259-1e78dfa8-b210-413a-8767-913958473f4c.png)


## Testing DHCP
To test DHCP, I used W1 and W2. For my first test, both DHCP servers were on. I run `ipconfig -release` and `ipconfig -renew`, and was able to get dynamically assigned IP addresses. I then repeated this test with only DHCP1 on and with only DHCP2 on. I was able to get addresses from DHCP both times.

**A successful test result:**

![image](https://user-images.githubusercontent.com/112715413/229963881-8b2e7a69-fd7c-4efd-b4f8-ee761b4337f0.png)


