# Overview
In this lab I will disable SSH root user access on dhcp01
## Steps

### Step 1: Start SSH
- open PuTTY through ad01 and enter dhcp01-aidan into the ssh box.

<img width="329" height="321" alt="image" src="https://github.com/user-attachments/assets/352a7bec-7315-4463-99ef-08424f665401" />

- log in with the dhcp user account (aidan)

<img width="480" height="309" alt="image" src="https://github.com/user-attachments/assets/5d8b08cf-f7e6-42e9-999f-808609e827ab" />

### Step 2: change ssh files

- sudo nano /etc/ssh/sshd_config
- find line that says PermitRootLogin and change it

<img width="472" height="381" alt="image" src="https://github.com/user-attachments/assets/385e16ec-c15f-4b05-925c-8b2e9486f0a1" />

- remove the # and 'prohibit-password' replace w/ 'no'

<img width="137" height="76" alt="image" src="https://github.com/user-attachments/assets/6222993b-23e0-49ba-8858-624433493a3f" />

- change another file: sudo nano /etc/ssh/sshd_config.d/01-permitrootlogin.conf
- in that file change 'yes' to 'no'
- restart sshd 'sudo systemctl restart sshd'
- open new cmd prompt and type 'ssh root@dhcp-aidan' to attempt to login as root (which should get denied)

<img width="491" height="245" alt="image" src="https://github.com/user-attachments/assets/243ddc44-8ff0-4a56-9bb5-b45d6834a38d" />

### Step 3: Check Logs
- sudo -i
- last -f /var//log/btmp
- journalctl -u sshd | grep -i "failed"

<img width="666" height="406" alt="image" src="https://github.com/user-attachments/assets/9ae7782a-1723-4912-b921-7423afdfb5ea" />

- to find roots UID > 'id root'

<img width="237" height="73" alt="image" src="https://github.com/user-attachments/assets/2173a38c-0507-49d5-99b6-cb51fb60be08" />

## Difference between /var/log/btmp and journalctl -u sshd

/var/log/btmp is a Linux log file that stores failed/bad login attempts, the logs conatin usernames, ip address, and timestamp of said login.
Journalctl -u sshd: journalctl displays all stored logs, -u sshd displays all logs related to the service sshd.