Lab 02 
09.08.26

### Overview
During this lab, I set up my ad01 VM. I correctly configured the network for my ad01 VM, then properly named it. I created a new forest in AD and now have a Domain Admin. Then used the DNS Manager to add new hosts in the forward lookup zones so that anyone using my ad01 as a DNS server (including itself) can resolve properly. Then added the reverse lookup zones for the forward lookup zones. Then I created two new users for my wks01 VM: one with administrative privileges and one without. Finally, I joined my newly created domain from wks01.
### Commands/tools Used
- ping, whoami, nslookup, hostname 
- learned to use DNS Manager, created DNS Records, Forward lookup zones, and reverse lookup zones; and also created new domain users and added them to their respective groups
### Issues + Fixes
- One issue I had when setting up ad01 on the network was that after I configured the IP gateway and DNS, the VM still couldn't connect to anything. I fixed this by rebooting ad01 and going into settings and enabling network discovery.