# dc1 Configuration

* Hostname: dc1

| User | PW  | Local or Domain |
| --------| ---------| ---------|
| Administrator | Bestteam23 | Local
| bestteam\Administrator | Bestteam23 | Domain

* Primary domain controller for bestteam.local domain

* PowerShell script installed ADDS and created domain

![image](https://user-images.githubusercontent.com/89802481/228693346-11371b53-e0c5-4050-8194-67fb2b6dc087.png)

![image](https://user-images.githubusercontent.com/89802481/228693447-70efeac8-2ac9-410e-8c1e-5e5b378c13a7.png)

* ``Get-ADDomainController -Filter *``

![image](https://user-images.githubusercontent.com/89802481/228699820-c968ee60-8955-4740-a6f9-3497d0a4e553.png)


# dc2 Configuration

* Hostname: dc2

| User | PW  | Local or Domain |
| --------| ---------| ---------|
| Administrator | Bestteam23 | Local
| bestteam\Administrator | Bestteam23 | Domain

* Secondary domain controller for bestteam.local domain

* PowerShell script installed ADDS and joined to domain

* DNS server needs to be pointed to primary DC first before the script is run with ``sconfig``



