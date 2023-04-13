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

## Group Policy
Goal: Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.

> Roaming User Profiles redirects user profiles to a file share so that users receive the same operating system and application settings on multiple computers. When a user signs in to a computer by using an account that's set up with a file share as the profile path, the user's profile loads to the local computer and merges with the local profile, if present. When the user signs out of the computer, the local copy of their profile, including any changes, merges with the server copy of the profile. Typically, a network administrator enables Roaming User Profiles on domain accounts.

Created ``Workstations`` OU and moved W1 and W2 Computer objects inside.

![image](https://user-images.githubusercontent.com/89802481/231615337-e7a1e1ff-6a37-4fa2-8677-0e6d4a1c0be0.png)

Created GPO on the ``Workstations`` OU called ``Workstation Profiles``

Computer Configuration > Administrative Templates > System > User Profiles > "Set roaming profile path for all users logging onto this computer"

![image](https://user-images.githubusercontent.com/89802481/231600602-9c50c32b-9669-4d85-953c-c206ba45ab59.png)

Enable the policy.

To give each user logging on to either workstation an individual folder for their profile within the DFS, specify the following value for the above GPO:

``\\bestteam.local\workstation-directories\%USERNAME%``

![image](https://user-images.githubusercontent.com/89802481/231615618-eb5d39c1-ba8f-469e-b88d-99e3fb5ebe0b.png)

 - - - - - - - - 

Then within the same GPO, redirect each specific folder that would be in a user's home directory to the DFS share path.

User Configuration > Policies > Windows Settings > Folder Redirection

For example, with the Desktop folder. 

Target tab. Setting: ``Basic - Redirect everyone's folder to the same location``

Target folder location: ``Redirect to the following location``

Root path: ``\\bestteam.local\workstation-directories\%USERNAME%\Desktop``

![image](https://user-images.githubusercontent.com/89802481/231615724-355393ce-1981-408a-af99-7a56cbd4915d.png)

After this, the ``bestteam-adm`` domain account was logged in and a corresponding profile folder was created on the DFS, syncing all data. When I created a file on w1, it appeared on w2 as well. 

On w1:

![image](https://user-images.githubusercontent.com/89802481/231615895-6432649c-f4e8-430a-8e22-03aa72bbef34.png)

On DFS share:

![image](https://user-images.githubusercontent.com/89802481/231615958-0beece4d-80a9-4836-8265-9ce2ae3ed6dd.png)

However, for the ``bestteam`` domain account, no profile folder was created and I received the below error. To solve this, I elevated the ``bestteam`` account to the Domain Admins group, logged in, received no error, then logged out and revoked it's position as a Domain Admin. The profile folder for ``bestteam`` appeared in the DFS share, however I could not view it from mgmt1 logged in as Domain Admin and it said I did not have read perms.

## Troubleshooting

![image](https://user-images.githubusercontent.com/89802481/231605019-80eb6052-c3de-430c-848c-0133e751846d.png)

* Added RW permissions for Domain Users group to both dfs1 and dfs2 shares

* Add perms to the GPO?
------------
bestteam-adm Account:
- Can see into DFS bestteam-adm profile folder
- Cannot see into DFS bessteam profile folder

bestteam Account:
- Cannot see into DFS bestteam-adm profile folder
- Can see into DFS bessteam profile folder

Essentially, each domain account can only view their respective DFS profile folders.

Desired perms:
- Domain Admin can read both folders in share
