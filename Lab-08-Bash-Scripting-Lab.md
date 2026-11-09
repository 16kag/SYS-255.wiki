# Overview:

- SSH into your Linux server from wks01 as a named Linux user (as opposed to a domain user), elevate to root, and then determine your bash version and where the actual bash program resides.  Consider downloading PuTTY if you are having formatting issues with ssh in Powershell.

## Step 1: Start - Deliverable 1

- run: awk -F '[:]' '{ print "group:" $1, " groupid:" $3 " members:" $4 }' /etc/group | grep wheel

<img width="417" height="46" alt="image" src="https://github.com/user-attachments/assets/aba0920f-0944-4cb2-b17f-a67c11a88659" />

## Step 2: Deliverable 2

- run: awk -F '[:]' '{ print "name:" $1, " uid:" $3, "group_id:" $4, " homedir:" $6, " shell:" $7 }' /etc/passwd

## Step 3: Brace expansion - Deliverable 3
- run: sudo yum install tree -y
- run: mkdir -p bashstuff/{dira,dirb,dirc}/sub1/sub2
- run: tree bashstuff/

<img width="350" height="150" alt="image" src="https://github.com/user-attachments/assets/1a7eb605-d5b9-4dec-8143-e3fecba7a733" />

- run: nano loop.sh
- enter the following: 

<img width="282" height="116" alt="image" src="https://github.com/user-attachments/assets/48f2357c-07dd-41ea-b004-e39564300ce6" />

- run: cp loop.sh pingSweeper.sh
- run: nano pingSweeper.sh
- enter the following:

<img width="295" height="102" alt="image" src="https://github.com/user-attachments/assets/d080a184-8150-45ea-919a-13ca5e603332" />

- run: nano nslu.sh
- enter the following:

<img width="281" height="97" alt="image" src="https://github.com/user-attachments/assets/60671a3c-7fee-492e-8361-68f4f80e5668" />

- run: nano pingSweeper.sh
- enter the following:

<img width="347" height="127" alt="image" src="https://github.com/user-attachments/assets/ca724f7e-c030-4397-97ac-2c0193818068" />

- output:

<img width="385" height="352" alt="image" src="https://github.com/user-attachments/assets/608ab1c4-c024-4204-bfd5-e9bf772043af" />


## Step 4: Deliverable 4

- run: nano nslu.sh
- enter the following:

<img width="297" height="117" alt="image" src="https://github.com/user-attachments/assets/1c8ba888-fb0f-4ba8-bbf2-5b268837ef07" />

- output:

<img width="410" height="71" alt="image" src="https://github.com/user-attachments/assets/57c779dd-5a91-41eb-ab8d-7e972be81eff" />

## Step 5: Deliverable 5

- run: nano nslu.sh
- enter the following:

<img width="277" height="147" alt="image" src="https://github.com/user-attachments/assets/3c7882f3-6cd7-460d-80d7-5c380a8b9cd7" />

## Step 6: nmap script - Deliverable 6

- run: sudo yum install nmap -y
- run: nano scan.sh
- enter the following:

<img width="186" height="137" alt="Screenshot 2026-11-08 214303" src="https://github.com/user-attachments/assets/4e32da85-2f72-4ad5-8bf7-c135b20c698b" />

- output:

<img width="451" height="472" alt="Screenshot 2026-11-08 214515" src="https://github.com/user-attachments/assets/07185843-4afb-4025-8a67-c263d67dc727" />





