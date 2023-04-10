* Goal: Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.

## Initial Config for both

``Set-ExecutionPolicy -ExecutionPolicy Unrestricted``

With basicSetup.ps1 script, I:
* Hostname
* Static network config
* Joined to domain

Then I:
* Created DNS A and PTR records on bestteam.local domain
* Made viewable within mgmt1

To allow pings to and from dfs1 and dfs2:
* ``netsh advfirewall firewall add rule name="ICMP Allow incoming V4 echo request" protocol="icmpv4:8,any" dir=in action=allow``

## DFS Creation

Install File Server role on dfs1 and dfs2:

![image](https://user-images.githubusercontent.com/89802481/230940271-1a48ed65-57e6-42ed-a57b-aa46f35f4f05.png)

On mgmt1, allow remote DFS management capability:

![image](https://user-images.githubusercontent.com/89802481/230940751-b4247e34-a355-4879-998d-4f7283423280.png)

![image](https://user-images.githubusercontent.com/89802481/230941201-5c643444-f057-4a3f-a86b-872dce3d4f7f.png)

On dfs1 and dfs2, install the DFS Replication role to allow data to be replicated between the DFS:

![image](https://user-images.githubusercontent.com/89802481/230941545-787c7c58-ff42-456f-abb3-c3886057fbbe.png)


## DFS Share

A shared folder can be created within Computer Management. Domain Admins have full control while everyone else can only read. A shared folder at ``C:\dfs1`` was created on dfs1 and another was created at ``C:\dfs2`` on dfs2.

![image](https://user-images.githubusercontent.com/89802481/230943635-9b2ebdf3-f4d9-4949-aa4b-92aa896c2183.png)

### mgmt1 Namespace

mgmt1 will be a namespace server allowing local files to be spread over to a DFS on the dfs1 and dfs2 machines (the shared folders I created earlier). I created a namespace called ``workstation-directories`` and allowed everyone to read and Domain Admins full control. 

![image](https://user-images.githubusercontent.com/89802481/230945934-d8b1dfe4-fbd0-40b1-b531-c2176d0a02e1.png)

![image](https://user-images.githubusercontent.com/89802481/230946022-4b6e638b-9239-4ec0-8cd6-98fb4bc1f388.png)

Test folder "TIM-TEST" and file within the workstation-directories share is viewable from multiple workstations.

![image](https://user-images.githubusercontent.com/89802481/230951265-c9f82f31-0347-4465-ac05-3503fb496439.png)




