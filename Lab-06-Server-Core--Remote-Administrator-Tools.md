# Objectives
In this lab, I will set up a Windows Server Core machine to act as my file server by using the command line to enact the changes
Connect to the fs01 server from ad02 using RSAT and add file services



## Steps
### Step 1: Starting Configuration
- set up an admin account
IP - 10.0.5.8
Default Gateway - 10.0.5.2 (fw01)
DNS server - 10.0.5.6
Computer name - FS01-aidan
Join Domain aidan.local
add user aidan.local\aidan-adm


### Step 2: Use RSAT to Manage FS01 via AD02
-navigate to Add Roles and Features Wizard by going to the manage tab in the top right hand corner on the server dashboard on AD02
-leave everything the same execpt when you get to the 'Features' tab
-Remote Server Administration Tools > Role Administration Tools > File services Tools > File Server Resource Manager Tools > install
-right click on All Servers > add servers > fs01 > FS01-aidan
 
<img width="428" height="423" alt="image" src="https://github.com/user-attachments/assets/84acb881-f833-4912-98e8-8fab02e46342" />

-create a new group called "Sales-Users" in the Groups OU folder in SYS255, add alice to the Sales-Users
-Sys255 > groups > rightclick > new > groups> Sales-Users

### Step 3 Use RSAT to add to FS01 and create a Sales Users share
- All servers > fs01-aidan > rightclick > Add roles and features > server roles > file and storage services > check file and iSCSI services, File server, and file server resource manager

<img width="339" height="296" alt="image" src="https://github.com/user-attachments/assets/8fb664c9-b99b-48cd-adf8-005dea8070c4" />


<img width="383" height="405" alt="image" src="https://github.com/user-attachments/assets/24c02c27-6b8c-410e-b3ef-83b1bd12f106" />

-run net shellcommand on fs01, this opens the firewall for managing the file server: netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes

<img width="696" height="158" alt="image" src="https://github.com/user-attachments/assets/46b53b83-889b-47ca-87ba-e06ff5ac2107" />

Go back to ad02 and on the left side:
file adn storage services > rightclick > file server resource manager > to check this:
<img width="310" height="172" alt="image" src="https://github.com/user-attachments/assets/a12421ea-470b-414b-83ee-b93ba45f509e" />

### Step 4: Create a new share on FS01 using Server Manager
server manager > file and storage services > shares > rightclick > new share > SMB Share - Quick > Fs01-aidan > select by volume > name it 'Sales' > add  

<img width="500" height="306" alt="image" src="https://github.com/user-attachments/assets/8acaf532-67ab-419d-8592-3094e34f095f" />
<img width="361" height="277" alt="image" src="https://github.com/user-attachments/assets/6bb51bed-a47e-44e6-8701-de91f711db06" />

rightclick Share > properties > permissions > customize permissions > share > slect a principal > Sales-Users > Full control > remove "everyone access to the share"

<img width="442" height="201" alt="image" src="https://github.com/user-attachments/assets/50cfcc79-da34-40d3-a343-15f052750ad1" />

### Step 5: Check permissions
Log in to Alice's account on wks02 and run the commands:
echo "Hi from Alice" > \\fs01-aidan\sales\hifromalice.txt
more \\fs01-aidan\sales\hifromalice.txt

Now log into bob on wks02 and run the command:
dir \\fs01-aidan\sales

### Step 6: Research and create a group policy to map the S:\ drive to the \\FS01\Sales share for all users in the Sales-Users group

-First, navigate to the Group Policy Management under Tools.
-Next, under the SYS255 folder create a GPO and link it here, call it 'Map S:\ Drive'
-Now we must configure the GPO settings: rightclick > edit > User configuration > preferences > windows settings > drive maps

<img width="598" height="406" alt="image" src="https://github.com/user-attachments/assets/a2fc1aaf-57e7-4a70-9af2-5f42e797410b" />

rightclick Drive Maps > new > mapped drive > fill out neccessary information:

<img width="295" height="324" alt="image" src="https://github.com/user-attachments/assets/f7fa7f3a-2153-4612-81b0-fed867bd66da" />

-Now navigate to the common tab settings > select run in logged-on users security context > select item-level targeting > click targeting.. > new item > OU > direct it to the policy you want to use (SYS255)

<img width="483" height="322" alt="image" src="https://github.com/user-attachments/assets/98f1db09-45f5-4682-8b8a-aa3388d32a05" />

-Drive maps should look like this now: 

<img width="583" height="396" alt="image" src="https://github.com/user-attachments/assets/00bab42e-3322-4d0a-8ffe-27eff060cf89" />

-Now go into Group Policy Management and under Map S:\ Drive add the user Sales-Users and remove authenticated users:

<img width="408" height="262" alt="image" src="https://github.com/user-attachments/assets/b546fea8-1e17-497a-924a-10ec29939ad9" />


-Now run gpupdate /force from ad02

<img width="302" height="114" alt="image" src="https://github.com/user-attachments/assets/709f4dc8-5dc2-4562-b772-a12e68d85f7d" />

-Now log into Alice on WK02 because she is in the Sales-Users group to check if the drive is there

## Issues
Issue 1: fs01 will not add to aidan.local domain

<img width="991" height="371" alt="image" src="https://github.com/user-attachments/assets/2e011522-5dda-4baa-92c0-eecdc10c16f3" />

FIX: added net01 to fs01 hardware config; needed to communicate with the WAN and the LAN
on ad02:
net share
Get-NetConnectionProfile
Get-Service ntds, kdc, dns, netlogon
dcdiag /test:advertising
- this shows if everything works:

<img width="996" height="428" alt="image" src="https://github.com/user-attachments/assets/ae8f6c35-c840-4df8-a452-542778fa9a23" />
<img width="574" height="564" alt="image" src="https://github.com/user-attachments/assets/5d38886c-9e45-4906-bc87-b67d5442d076" />

still on ad02 (make sure powershell is running as administrator)
Set-NetFirewallProfile -All -Enabled False
now on fs01:
ipconfig /flushdns
nltest /dsgetdc:aidan.local /force
since the nltest succeeded:
Set-NetFirewallProfile -All -Enabled False
Then:
Disable-NetAdapter -Name "Ethernet" -Confirm:$false
Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ServerAddresses 10.0.5.6
ipconfig /flushdns
nltest /dsgetdc:aidan.local /force
if nltest doesnt show an error:
Add-Computer -DomainName aidan.local -Credential AIDAN\aidan.giles-adm -Restart
