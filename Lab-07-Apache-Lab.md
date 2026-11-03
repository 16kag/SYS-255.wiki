# Objective
Setup web01, install httpd, configure httpd, join web01 to AD domain
Web01 ip: 10.0.5.10, hostname: web01-aidan

## Steps
### Step 0: setting up VM
use nmtui and configure this vm

<img width="339" height="223" alt="image" src="https://github.com/user-attachments/assets/fd0c587e-816e-4fe4-b35c-7547d3fa4c3e" />
<img width="533" height="341" alt="image" src="https://github.com/user-attachments/assets/d1de61ad-57a1-4b58-8dad-51a6700da760" />

### Step 1: SSH Security
log into localhost using champuser
diable remote root ssh access:
nano /etc/ssh/sshd_config
find "#permitrootlogin" and delete the # and remove the rest and replace with "no":

<img width="232" height="222" alt="image" src="https://github.com/user-attachments/assets/2721f872-f840-4bf2-941a-3635fb1ee34f" />

next, restart sshd with: systemctl restart sshd
and then log out and back in

create a new account: sudo useradd -m aidan, sudo passwd aidan, sudo usermod -aG wheel aidan
now create the PTR records for the new vm:

<img width="404" height="211" alt="image" src="https://github.com/user-attachments/assets/725d425e-891e-4aa6-a890-c3bca418fde8" />

use: sudo dnf install bind-utils -y  to get nslookup command on web01

<img width="519" height="132" alt="image" src="https://github.com/user-attachments/assets/bbf6a00f-065b-4a50-a97b-5b30a7bf954b" />

## Step 2: Running Apache
first download httpd:
sudo dnf update -y && sudo dnf install httpd -y

now we enable it: sudo systemctl enable httpd

Add ports 80/tcp & 443/tcp or HTTP and HTTPS defined services to your firewall permanently:
sudo firewall-cmd --permanent --zone=public --add-port=80/tcp
sudo firewall-cmd --permanent --zone=public --add-port=443/tcp

<img width="744" height="94" alt="image" src="https://github.com/user-attachments/assets/49608bcf-97cf-436e-8451-79ac8a3dec37" />

<img width="713" height="391" alt="image" src="https://github.com/user-attachments/assets/f05decfb-f257-4b0a-b667-c8d60d75a8c5" />

- systemctl enable httpd
- systemctl start httpd

<img width="880" height="242" alt="image" src="https://github.com/user-attachments/assets/e6c5ee9b-fe23-4d08-88e8-72b183d5f0a7" />

make sure firewall allows the connection: 

sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

in order to reach the website goto: http://web01-aidan

<img width="716" height="492" alt="image" src="https://github.com/user-attachments/assets/063fe69b-3360-4b2b-8510-ae936db42780" />


sudo nano /etc/httpd/conf.d/welcome.conf
Put '#' in front of all the lines in the file to turn them into comments
create a new file
sudo nano /var/www/html/index.html

<img width="493" height="83" alt="image" src="https://github.com/user-attachments/assets/61265d4e-0d5f-4c67-9e77-89233dd3787f" />

check to see if the webpage is updated

*ISSUE* webpage wont connect

*FIX*
webpage content was in the wrong file

sudo mv /etc/httpd/conf.d/welcome.conf /var/www/html/index.html

sudo restorecon -v /var/www/html/index.html

sudo apachectl configtest (make sure is says 'Syntax OK')

sudo systemctl status httpd

- check to make sure ip addr didnt get reconfiged
ip -4 addr show ens18
sudo nmcli device connect ens18

## Step 3: PHP
sudo yum install -y php
systemctl restart httpd
sudo nano /var/www/html/index.php
enter this text: 
<img width="314" height="130" alt="image" src="https://github.com/user-attachments/assets/452e7ba1-2b30-4fde-b231-45bca75b77c8" />

connect to webpage on wks02 to see if it worked http://web01-aidan/index.php

<img width="401" height="398" alt="image" src="https://github.com/user-attachments/assets/e65c54f3-67bc-411b-8d01-a57729574615" />
 
Install realmd samba samba-common oddjob oddjob-mkhomedir sssd
type y

sudo realm join --user=aidan.giles-adm@AIDAN.LOCAL aidan.local
realm list to confirm it worked

<img width="879" height="330" alt="image" src="https://github.com/user-attachments/assets/d87145b8-424b-4a4e-b741-8957a5daf0f7" />

<img width="778" height="98" alt="image" src="https://github.com/user-attachments/assets/c1462e20-4130-4a46-977f-28e57c08d8c8" />

<img width="417" height="206" alt="image" src="https://github.com/user-attachments/assets/994f4fa4-4e90-4a04-9db8-d165bdbf7b52" />
