# mgmt2 configuration

* Hostname: mgmt2

![image](https://user-images.githubusercontent.com/97900508/230781126-1bd86f77-7788-4129-b199-0d2c939ae665.png)


Using netplan to configure the IP, DNS, and gateway address:

* `sudo vi /etc/netplan/00-installer-config.yaml`
* IP = 172.16.1.16
* DNS = 172.16.1.12
* Gateway = 172.16.1.2

![image](https://user-images.githubusercontent.com/97900508/230780896-02507ee5-45bd-4300-bf10-4a479f48c6bc.png)

* Adding a DNS record for mgmt2 on dc1 

![image](https://user-images.githubusercontent.com/97900508/230781057-06b638a9-cb71-4975-9501-f452511c3d3f.png)


## Setting up OpenSSH on mgmt1, dc1, and dc2

* Using these commands: 

* `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`

* `Start-Service sshd`

* `Set-Service -Name sshd -StartupType 'Automatic'`

* `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`

* `New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

![image](https://user-images.githubusercontent.com/97900508/230781496-e55ae22d-3202-438b-b212-3a5300658c2e.png)

## Setting up passwordless ssh on linux boxes 
### Basic Setup
* Create a Deployer user account with the same password on each box
* Ensure Deployer can elevate to root
* On each machine, create the file **/etc/sudoers.d/sys265**
* Add the line `deployer ALL=(ALL) NOPASSWD: ALL`

![image](https://user-images.githubusercontent.com/112715413/231252743-06b5c33c-7cb2-4069-9d06-ae336dee1dba.png)

* This will allow the Deployer user to elevate to root without being prompted for a password, which is essential when using Ansible for installations and configuration changes
### Creating Keys
* `ssh-keygen`
* `ssh-copy-id user@hostname`
* `eval $(ssh-agent)`
* `ssh-add -t 14400`

![image](https://user-images.githubusercontent.com/97900508/230782743-6540be44-da12-4d8b-8899-dd9a0a8b4b28.png)

## Installing ansible

`sudo apt install ansible sshpass python3-paramiko `

![image](https://user-images.githubusercontent.com/97900508/230781223-d932a5d9-3f2c-4448-81da-a686f6484fa3.png)

## Testing Ansible
To ensure Ansible was working and that we had connections to all necessary hosts, we created an [inventory.txt](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/blob/00d60724b9b2d293f55392b9f4cfa3e79d408d80/configFiles/ansibleConfigs/inventory.txt) file, and used it to differentiate between Windows and Linux boxes. We then used Ansible's ping module to ensure that we could run playbooks on all hosts. 
* For Windows: `ansible windows -i inventory.txt -m win_ping -u bestteam-adm@bestteam.local --ask-pass`

![image](https://user-images.githubusercontent.com/112715413/231254034-edb64b4f-25b1-4eb8-9198-1522241f76c6.png)

* For Linux: `ansible centos -i inventory.txt -m ping`

![image](https://user-images.githubusercontent.com/112715413/231255209-b94cd5a5-92ce-4725-b42d-607d23384675.png)

# MGMT2 as an Ansible Controller
To fulfill RVTM requirements 4, 11, 12, 13, and 14, we had to use MGMT2 as an Ansible controller and deploy a variety of accounts and services across several different machines. This section will cover the use of Ansible to deploy Windows domain user accounts, Linux local accounts, apt and yum packages, and the application Gitlab on the Util machine.


