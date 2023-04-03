# Summary

The following configuration is for the pfSense firewall that separates our virtual LAN and WAN environments. All other devices in the environment are located on the LAN, meaning that fw1 was essential to have configured before continuing with other devices.

## Network

The firewall needs two network adapters to access both the WAN and LAN. A second adapter can be added  via vSphere settings. Ensure that one adapter is configured for the WAN and the other for the LAN, as shown below.

![image](https://user-images.githubusercontent.com/89802481/228660030-a14eb67a-0801-48ab-a5a0-d6ec804a9eeb.png)

![image](https://user-images.githubusercontent.com/89802481/228915175-8ff86736-c091-4718-9526-19b424600d2e.png)

For the WAN, the upstream gateway address is 10.0.17.2. When asked about using HTTP for the webConfigurator protocol, select yes, as this protocol determines how to access the firewall via a browser.

![image](https://user-images.githubusercontent.com/89802481/212731776-e91e051c-248f-4a1e-a0f6-66a70bab3090.png)

We are also not using DHCP or IPv6 on the firewall so these prompts can be denied.

| Adapter | Network  | IP            |
| --------| ---------| ------------- | 
| em0     | WAN      | 10.0.17.202/24
| em1     | LAN      | 172.16.1.2/24


To finalize the configuration, firewall settings need to be accessed through a browser. But before we can do that, a client workstation (w1 or w2) needs to be configured with a working browser.

-------------------------------------------

##### fw1 GUI Creds

| User | PW  |
| --------| ---------|
| admin     | pfsense |

-------------------------------------------

In a browser, I navigated to ```https://10.0.5.2``` to finish configuring the firewall, where I set its hostname, added to it to the bestteam.local domain, set its DNS to be 8.8.8.8, and unblocked private networks from accessing the firewall as our virtual WAN is a private network.

![image](https://user-images.githubusercontent.com/89802481/213949529-33a9905b-ed4c-4c6c-b3b5-e3d81f0b5a4e.png)



