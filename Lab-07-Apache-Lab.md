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

