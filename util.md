# Summary
The following configuration is for a CentOS 7 *[ADD SERVICE-NAME HERE]* server, named util. 

## Initial Config

The network and other basic system configurations for CentOS 7 were done manually and not via script, unfortunately, due to troubles with moving a Bash script from local storage to virtual storage. The procedures outlined in the script were simply implemented manually here, including:
* Creating a local admin user
* Configuring the network adapter
* Setting the hostname

### Domain Join

The realmd service needs to be installed before joining a Linux system to a Windows domain. Use the following commands to install and then join:

```
sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
realm join --user=Administrator@bestteam.local bestteam.local
```

Use the ``realm list`` command to see what domain a Linux machine is joined to:

![image](https://user-images.githubusercontent.com/89802481/230455072-4ff8968a-2d31-4944-b9ca-fcc3d1d2d08c.png)



