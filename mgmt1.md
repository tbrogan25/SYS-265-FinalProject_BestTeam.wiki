[mgmt1 Configuration](https://github.com/tbrogan25/SYS-265-FinalProject_BestTeam/wiki/mgmt1/mgmt1-configuration)

* Hostname: mgmt1

| User | PW |
| ------------- | ------------- |
| Administrator  | Bestteam23  |
| bestteam\Administrator | Besteam23 |


* Using sconfig to configure the IP, DNS, and gateway address: 
* IP = 172.16.1.14
* DNS = 172.16.1.12
* Gateway = 172.16.1.2

![image](https://user-images.githubusercontent.com/97900508/228874616-ec13b0c0-259d-47c7-ab63-087aba6144fc.png)

* Joining to bestteam.local

![image](https://user-images.githubusercontent.com/97900508/228876338-b3e4f1ef-a3a6-43e5-84a1-b4ff76eae6f2.png)


* Creating Domain Users

| User  | PW|
| ------------- | ------------- |
| BestTeam  | Goatteam23  |
| BestTeam-adm  | Goatteam23  |

![image](https://user-images.githubusercontent.com/97900508/228885685-11c196ad-17af-441e-948a-f912ac0c687b.png)

DNS Records
* Adding an A and PTR record for fw1

![image](https://user-images.githubusercontent.com/97900508/228885936-3169e590-8f9a-4adf-a10c-58b32bbc6baf.png)

* Adding a Reverse Lookup Zone for 172.16.1
* Manually adding PTR records for dc1 and mgmt1

![image](https://user-images.githubusercontent.com/97900508/228886317-d0a334e7-7497-4a34-b198-4f40d6129bf1.png)



