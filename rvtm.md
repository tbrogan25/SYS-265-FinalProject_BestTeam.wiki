| Requirement | Description | Test |
| --- | --- | --- |
| 1 | Redundant AD infrastructure using [DC1 & DC2](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/wiki/dc1,-dc2). One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1| [1](https://drive.google.com/file/d/1QPEIJNVRSz_MFxR_xm9D0cOZHzyzrgkd/view?usp=share_link)
| 2 | [DHCP1 and DHCP2](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/wiki/dhcp1,-dhcp2) should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1| [2](https://drive.google.com/file/d/1F-Q1fVpqy8ykXG8GfOaRP9TvVYvgH9Tn/view?usp=share_link)
| 3 |[MGMT2](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/wiki/mgmt2) will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems| [3](https://drive.google.com/file/d/1cMqJIhpEIgxqZpVCtoCgAyaukeRRrG7H/view?usp=share_link)
| 4 | [Util](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/wiki/util) will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook| 
| 5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems| [5.1](https://drive.google.com/file/d/1UzaBGISt5E2BfvLk14A5TfRE_KPQ2s2m/view?usp=share_link) <br> [5.2](https://drive.google.com/file/d/1R4snid3UYqLafEXEraDf4C0KUurLBjmd/view?usp=share_link) <br> [5.3](https://drive.google.com/file/d/1TksbP-QTWaXFwHS0ME2c_YQ-sVFdIIQH/view?usp=sharing)
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements)|
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)| [7](https://drive.google.com/file/d/1_1wo4zkiSJmJD4JmdaNz6aue0I-d6O7l/view?usp=sharing)
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another|
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1|
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share| [10](https://drive.google.com/file/d/1vN0b7Ir1VOOMZAe7zTgvXkzPDvOe4-aZ/view?usp=sharing)
| 11 | Use Ansible to install an apt-package|
| 12 | Use Ansible to install a yum package|
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password|
| 14 | Use Ansible to add a new Windows domain user|
