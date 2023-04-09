# mgmt2 configuration

* Hostname: mgmt2

![image](https://user-images.githubusercontent.com/97900508/230781126-1bd86f77-7788-4129-b199-0d2c939ae665.png)


* Using netplan to configure the IP, DNS, and gateway address:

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

### Creating Keys
* `ssh-keygen`
* `ssh-copy-id user@hostname`
* `eval $(ssh-agent)`
* `ssh-add -t 14400`

![image](https://user-images.githubusercontent.com/97900508/230782743-6540be44-da12-4d8b-8899-dd9a0a8b4b28.png)

## Installing ansible

`sudo apt install ansible sshpass python3-paramiko `

![image](https://user-images.githubusercontent.com/97900508/230781223-d932a5d9-3f2c-4448-81da-a686f6484fa3.png)



