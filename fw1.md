# fw1 Configuration

## Network

| Adapter | Network  | IP            |
| --------| ---------| ------------- | 
| em0     | WAN      | 10.0.17.117/24
| em1     | LAN      | 172.16.1.2/24

* Two vCenter network adapters: WAN, LAN

![image](https://user-images.githubusercontent.com/89802481/228660030-a14eb67a-0801-48ab-a5a0-d6ec804a9eeb.png)

* Assign networks to each adapter; then assign addresses to each adapter

![image](https://user-images.githubusercontent.com/89802481/228661631-34d77888-13f4-4578-b59a-9ef363cc1981.png)

* Upstream WAN gateway: 10.0.17.2/24

## Web GUI Configuration

| User | PW  |
| --------| ---------|
| admin     | pfsense |

* ``http://172.16.1.2``

* Hostname: fw1

* DNS: 8.8.8.8

* Unblock private network addresses

![image](https://user-images.githubusercontent.com/89802481/228668328-74123527-08b3-4928-a3c0-fb0eaf2b5295.png)
