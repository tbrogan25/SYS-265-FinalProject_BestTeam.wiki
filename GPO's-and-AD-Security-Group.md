## Domain Group Policies

* Remote Desktop

* Allowing the Remote Desktop port through the Windows Firewall
* Creating an inbound rule: 
![image](https://user-images.githubusercontent.com/97900508/232327667-b2ce6a31-bb66-4a77-b587-6f93cc24b41e.png)

* Enabling Remote Desktop Services
![image](https://user-images.githubusercontent.com/97900508/232327762-f269bba0-d910-4bec-8856-b5ff60cd9cda.png)

* ![image](https://user-images.githubusercontent.com/97900508/232327782-5298f204-a85b-47be-bfdd-bc78c7bd28b3.png)

## Desktop Wallpaper

* Enabling Desktop Wallpaper on GPO management 
![image](https://user-images.githubusercontent.com/97900508/232327482-ea6d5198-a282-4b28-a874-79774db60c3c.png)

* Adding the location of the image file using a UNC path

![image](https://user-images.githubusercontent.com/97900508/232327496-3cbfb995-8695-4be6-bf26-a59b0164a549.png)


## AD Security Group

* Linux-admins

* Going into Active Directory Users and Computers
* Adding a Security group called "linux-admins"
* Adding the appropriate members such as BestTeam-adm, BestTeam, Domain Admins, and Domain Controllers

![image](https://user-images.githubusercontent.com/97900508/232327438-13ebe217-738a-49d2-9531-f03cb47cf4c7.png)

* Adding a newline into /etc/sudoers

![image](https://user-images.githubusercontent.com/97900508/232328178-c3c5060b-fb2d-4188-8aae-f6eeb88ba4e6.png)

* That line allows for members of the AD security group to sudo to root on the linux systems 


