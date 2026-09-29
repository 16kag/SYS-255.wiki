## Objective
The main focus of this lab is to install and configure Linux DHCP services on my dhcp01 box.

## Steps
### Step 1 - Turn off IE Security for Admins
- Start ad01
- Navigate to Internet Explorer Enhanced Security Configuration under Local Server>Properties>IE Enhanced Security Config> On> Off
- Under the Administrators tab, switch to Off
<img width="798" height="531" alt="image" src="https://github.com/user-attachments/assets/7a262aaf-cd63-46cd-84ab-8dd4f9fcfd11" />

### Step 2: Install PuTTY
- Open Edge
- chiark.greenend.org.uk/~sgtatham/putty/
<img width="602" height="657" alt="image" src="https://github.com/user-attachments/assets/15acf7c1-3e49-491e-9902-6858d3d64ed7" />

### Step 3: Connect via PuTTY
- open configurator: 

<img width="1000" height="447" alt="image" src="https://github.com/user-attachments/assets/40308cce-2d73-40c1-8159-ef792b251a9a" />

- enter desired connection into host name box > open
- enter credentials:

<img width="384" height="128" alt="image" src="https://github.com/user-attachments/assets/caeb9daf-a182-443e-9371-d416b4ea5a84" />

### Step 4: Install DHCP Services
- pwd && hostname && whoami
- sudo dnf install -y dhcp-server 
- this will allow me to install DHCP onto the server through dnf update manager
<img width="492" height="306" alt="image" src="https://github.com/user-attachments/assets/b8a21a2e-1f6e-429b-9458-786ea8b51f04" />

### Step 5: Configuring DHCP Services
- sudo -i 
this is to switch to the system user briefly
- cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
this copies the dhcp.conf file and creates a .bak file for a backup of the conf file
- vi /etc/dhcp/dhcpd.conf
vi is a text editor like nano
- change the domain-name to yourname.local & add content

<img width="454" height="244" alt="image" src="https://github.com/user-attachments/assets/93a65c2a-45f5-40a1-9618-6b1c0e3024a5" />

### Step 6: Starting DHCP Services
- systemctl start dhcpd
- now we must enable the service to start at boot
- systemctl enable dhcpd

<img width="881" height="44" alt="image" src="https://github.com/user-attachments/assets/07543f14-3d5c-4d6b-9b9b-d0216b0b22ff" />

### Step 7: Configuring the Firewall to allow incoming DHCP requests
- ** THESE COMMANDS ARE VERY IMPORTANT **
- firewall-cmd --add-service=dhcp --permanent
- firewall-cmd --reload
- firewall-cmd --list-all
- this command shows the default firewall that allows dhcpv6-client and ssh
- next step is to log out of PuTTY (exit, exit)

<img width="537" height="327" alt="image" src="https://github.com/user-attachments/assets/be4b41b1-772b-4beb-ad9f-3b6f2a6f6c70" />


### Step 8: Windows 10 DHCP Client
- now we are going to re configure wks01 to use dynamic addressing rather than static.
- settings > Network & Internet > Status > Change adapter options > *right click* on Ethernet > Properties > IPv4
- change both configs to auto

<img width="473" height="620" alt="image" src="https://github.com/user-attachments/assets/130fb514-cafe-4079-8739-2467f8594490" />






## Issues
- Step 6 on startup error message reads: Job for dhcpd.service failed because the control process exited with error code
- I beleived this to be due to the wrong DNS entered, but upon futher inspection, when I tried restarting dhcpd.service it failed due to error code?
<img width="736" height="81" alt="image" src="https://github.com/user-attachments/assets/323299ff-13c7-4d0d-9d1b-4e55672e9b16" />

- ISSUE FIXED: config file was configured incorrectly: 

<img width="454" height="244" alt="image" src="https://github.com/user-attachments/assets/28d42824-df47-416f-b9d1-b1b3341b7165" />


## Commands / Tools used
- vim file_name, a, :w, :q
