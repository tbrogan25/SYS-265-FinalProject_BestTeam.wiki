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

## Using Ansible to Create Windows Users
To deploy Windows Domain user accounts, I used the community.windows.win_domain_user Ansible module. As you can see in the [windowsUserCreation.yml](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/blob/00d60724b9b2d293f55392b9f4cfa3e79d408d80/configFiles/ansibleConfigs/windowsUserCreation.yml) file, I also had to specify the account username and password, and an AD-joined account with sufficient privileges to create the account. Prior to running this playbook, I made a new OU called Ansible Users on DC1, as well as an ansibleDeployer account, so that our named admin credentials were not viewable within the playbook. I then used the command `ansible-playbook userCreation.yml -i inventory.txt -u ansibleDeployer@bestteam.local --ask-pass` to run the playbook and create the user. 

**Running the Playbook:**
![image](https://user-images.githubusercontent.com/112715413/231560725-18fcd875-ecee-4264-b407-bda97477324a.png)

**testUser appears in the OU:**

![image](https://user-images.githubusercontent.com/112715413/231561151-a1f25f9e-1015-4108-aad5-254913f42524.png)

## Using Ansible to Create Linux Users
I used a very similar process to create Linux users via Ansible. In this case, User Creation is the first task within the [linuxAnsible.yml](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/blob/00d60724b9b2d293f55392b9f4cfa3e79d408d80/configFiles/ansibleConfigs/linuxAnsible.yml) file. It uses ansible.builtin.user module, which requires a username and password for the new user. This was interesting to configure, because it actually wanted a SHA-512 hash instead of a plain-text password. I used the command `mkpasswd --method=sha-512 fakePassword >> linuxAnsible.yml` to convert the password to the hash and pipe it into the .yml file. I was then able to run the playbook and create the accounts using the command `ansible-playbook linuxAnsible.yml -i inventory.txt`.

**A Successful Playbook Run:** 

![image](https://user-images.githubusercontent.com/112715413/231563686-0fed1984-9e1e-4c51-87c4-54bc953db525.png)

**A Successful Login from the linuxTest User on DHCP1**

![image](https://user-images.githubusercontent.com/112715413/231566360-22573fb2-2a66-4bc6-9ad0-19555cf85d45.png)

## Deploying an APT Package with Ansible
Deploying an APT package was the third task of the [linuxAnsible.yml](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/blob/00d60724b9b2d293f55392b9f4cfa3e79d408d80/configFiles/ansibleConfigs/linuxAnsible.yml) playbook. I decided to install Apache2 by using the ansible.builtin.apt module. This was quite simple, as I just had to specify the name of the package and the state. I set the state to present, because I wanted Apache to be installed. For this to work, I had to set up an SSH connection and passwordless login to Docker (an Ubuntu Linux server), using the steps outlined above. I then was able to run the playbook using the command ` ansible-playbook linuxAnsible.yml -i inventory.txt`. The play ran successfully, and apache was installed.

**APT Install Apache2:**

![image](https://user-images.githubusercontent.com/112715413/231568146-77a5fb08-11a3-4015-a2f2-0cfc85b6f239.png)

**Apache2 Active and Running:**

![image](https://user-images.githubusercontent.com/112715413/231568373-839c6b9d-d657-4eb8-9639-af7d6a408951.png)

## Deploying a YUM Package with Ansible
Deploying a YUM package was the second task of the [linuxAnsible.yml](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/blob/00d60724b9b2d293f55392b9f4cfa3e79d408d80/configFiles/ansibleConfigs/linuxAnsible.yml) playbook. It used a very similar process as installing the APT package. I decided to install httpd by using the ansible.builtin.yum module. This was quite simple, as I just had to specify the name of the package and the state. I set the state to present, because I wanted httpd to be installed. I then was able to run the playbook using the command `ansible-playbook linuxAnsible.yml -i inventory.txt`. The play ran successfully, and httpd was installed.

**YUM Install httpd:**
![image](https://user-images.githubusercontent.com/112715413/231569636-7a1370e3-3fa4-4fb6-8376-df5616cc9c36.png)

**httpd is present:**
![image](https://user-images.githubusercontent.com/112715413/231570284-fe2f7fd0-6fa3-40c5-a7b2-64a631e1285f.png)

## Deploying a Service on Util via Ansible
For the Ansible Service deployment on Util, we chose to install Gitlab. Gitlab is a GUI management system for using git and accessing git files from CLI-only servers. I pulled the configuration files from Ansible Galaxy with the command `ansible-galaxy install geerlingguy.gitlab`. I then had to customize the URL to fit our environment. I did that by creating a [/vars/main.yml](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/blob/00d60724b9b2d293f55392b9f4cfa3e79d408d80/configFiles/ansibleConfigs/geerlingguy.gitlab/vars/main.yml) file, and appending the line `gitlab_external_url: "https://gitlab.util"`. I then updated the DNS records on DC1 to ensure that gitlab.util pointed to 172.16.1.17.

The playbook actually failed the first time I ran it, because it needed to curl a file, and Util did not have curl installed. I used the command `sudo yum install curl` to install curl, then ran the playbook again. It actually didn't work the second time either. After looking through the error logs on Util, I determined that the issue was that some of the commands within the playbook required root level access, and it wasn't properly elevating to allow that. I went into the [/tasks/main.yml](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/blob/00d60724b9b2d293f55392b9f4cfa3e79d408d80/configFiles/ansibleConfigs/geerlingguy.gitlab/tasks/main.yml) file, and updated each task after the error occurred to allow elevation to root by adding the line `become: true`. After that, I was able to run the playbook successfully!

**The final, successful playbook run:**
![image](https://user-images.githubusercontent.com/112715413/232093084-31526d60-9435-42c8-9cad-f5cbe2f1191f.png)

After the playbook ran successfully, it was time to access Gitlab from W2. The first time I tried this, the Gitlab symbol came up, along with an error message about response time. After I determined that it was a memory issue on Util, we were able to assign Util more memory, and access Gitlab.

**The Original Gitlab Message:**
![image](https://user-images.githubusercontent.com/112715413/232094012-ae50b3e6-b158-493c-b737-58e8e5990178.png)

To reset the default password, I ran the command `sudo gitlab-rake "gitlab:password:reset"` on Util. I was able to set the password to a password of my choice, which I then used to log in to the Gitlab User UI. I was able to navigate throughout the UI, and it is working as intended.

**A Fully Functional Gitlab:**
![image](https://user-images.githubusercontent.com/112715413/232095865-3b52d600-d4cb-4bb2-89ab-960e0770b845.png)

