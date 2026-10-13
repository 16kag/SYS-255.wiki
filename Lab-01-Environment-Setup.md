Lab 01 
9.01.26

### Overview
- In this lab, I set up my fw01 and wks01 Windows VMs. I had to reconfigure my setup due to an error on my part: I incorrectly chose the wrong bridge connection for my fw01 VM, which, after fixing, solved all my problems and reconfig.
### Issues
- This lab was particularly tricky for me. I had some issues setting up the bridge for my fw01 VM and then had to redo the WAN and LAN configs for fw01. I also had to double-check that my DNS server on my wks01 VM was correct by going into:
- Control Panel > Network and Internet > View network status and tasks > change adapter settings > rightclick 'ethernet' > properties > double click IPv4 > change DNS server below

- fw01 config:
net0 - SYS-255-02-WAN, BC:24:11:EA:B7:D5
net1 - SYS-255-02-LAN-aidan.giles, BC:24:11:B2:AA:9E
- wks01 config:
net0 - SYS-255-02-LAN-aidan.giles, BC:24:11:71:29:FE
- ad01 config:
net0 - SYS-255-02-LAN-aidan.giles, BC:24:11:6C:D7:E5
- dhcp01 config:
net0 - SYS-255-02-LAN-aidan.giles, BC:24:11:50:BC:89

<img width="701" height="578" alt="image" src="https://github.com/user-attachments/assets/ae36178c-0acd-4019-b5ca-4bd15c80c6e5" />



wks01 
<img width="981" height="768" alt="image" src="https://github.com/user-attachments/assets/fa716d03-c901-419b-a764-261700072764" />
