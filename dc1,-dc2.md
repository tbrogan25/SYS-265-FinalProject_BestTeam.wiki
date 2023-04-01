# Summary
The following configuration is for two domain controllers, named dc1 and dc2. dc1 is the primary domain controller for the domain ``bestteam.local`` while dc2 is a secondary domain controller. ADDS data is replicated between the two machines meaning that if one domain controller is shut down, the other will provide AD services for the domain. 

Both domain controllers were initially configured with the [basicSetup.ps1](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/blob/235c8b065debdf47a903f760337ee29f6298a1a9/windowsScripting/basicSetup.ps1) script, then ADDS was installed and configured via the [redundantAD.ps1](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/blob/main/windowsScripting/redundantAD.ps1) script. A physical USB was also used to run these scripts.

# dc1 Configuration

## Initial Config 

dc1 is the primary domain controller for the ``bestteam.local`` domain

| User | PW  | Local or Domain |
| --------| ---------| ---------|
| Administrator | Bestteam23 | Local
| bestteam\Administrator | Bestteam23 | Domain

Both of the above accounts were created automatically: the local administrator created upon first login, and the domain administrator upon installing AD.

After configuring the network information with the aforementioned script, the second PowerShell script installed ADDS and created the domain

## Domain Creation

Because the script can be run on servers intending to be both primary and secondary domain controllers, it asks for clarification regarding the type of DC it will be. ADDS is installed, then the user is prompted for the domain name they want to create. This process includes a prompt for a SafeModeAdministratorPassword which is used to log-in to safe mode, and then a reboot. Afterwards, the user is prompted to log in as the new domain administrator.

![image](https://user-images.githubusercontent.com/89802481/228904379-4b661e70-927d-40a0-8c09-58ff5ca5bfd2.png)

![image](https://user-images.githubusercontent.com/89802481/228693447-70efeac8-2ac9-410e-8c1e-5e5b378c13a7.png)


# dc2 Configuration

## Initial Config 

dc2 is the secondary domain controller for the ``bestteam.local`` domain

| User | PW  | Local or Domain |
| --------| ---------| ---------|
| Administrator | Bestteam23 | Local
| bestteam\Administrator | Bestteam23 | Domain

## Promoting to Secondary DC

When running the PowerShell script to install ADDS and join the existing domain, simply answer ``n`` when asked if the server will be primary domain controller and ``y`` when asked if it will be a secondary one.

The only big difference between the commands for a secondary DC compared to those used  to set up a primary DC is the fact that the DNS server of the secondary DC needs to be the primary DC. The script includes this functionality then adds a secondary DNS server of itself.


# Redundancy

dc1 and dc2 are now both domain controllers for the ``bestteam.local`` domain, with Active Directory data being replicated between the two. The amount of domain controllers on a given domain can be checked with the following command:

* ``Get-ADDomainController -Filter *``

![image](https://user-images.githubusercontent.com/89802481/228905878-97e5c02d-d756-4beb-a106-7a051115532b.png)

Upon shutting down dc1, the primary domain controller, I was still able to log-in to both existing domain users on w1 and verify that dc2 was the domain controller I was using:

![image](https://user-images.githubusercontent.com/89802481/228900003-33db59be-23b8-44a4-9712-f07ac90f92ef.png)

Below is a similar screenshot logged in as ``bestteam\bestteam`` when dc2 has been shut down:

![image](https://user-images.githubusercontent.com/89802481/228901375-5b2f6a33-1448-43ec-93e8-0cdb58b6bb8d.png)

