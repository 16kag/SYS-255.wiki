### Objectives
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


### Step 2:



## Issues
issue 1: fs01 will not add to aidan.local domain

<img width="991" height="371" alt="image" src="https://github.com/user-attachments/assets/2e011522-5dda-4baa-92c0-eecdc10c16f3" />

FIX: added net01 to fs01 hardware config, needed to communicate w the WAN and the LAN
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
