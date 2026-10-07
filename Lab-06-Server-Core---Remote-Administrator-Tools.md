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
