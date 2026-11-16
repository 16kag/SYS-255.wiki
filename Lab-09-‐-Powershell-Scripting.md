# Overview


## Step 1 
Create an alias
Set-Alias -Name disappear -value clear

<img width="973" height="244" alt="image" src="https://github.com/user-attachments/assets/6166899a-d125-4278-9c60-acfa27f6a58d" />

<img width="290" height="110" alt="image" src="https://github.com/user-attachments/assets/b99a8cb2-5c78-4288-9190-878c6858f459" />


## Step 2

mkdir scripting ; cd scripting ; notepad servers.txt
$servers=Get-Content .\servers.txt
foreach($server in $servers)
{
Write-Host $server
}

notepad .\servers.ps1
cat .\servers.ps1
$servers = Get-Content .\servers.txt
foreach ($server in $servers)
{
Write-Host $server
ping -n 1 $server
}


<img width="625" height="709" alt="image" src="https://github.com/user-attachments/assets/a890463f-c917-4cd2-bf70-6e42ded16274" />

## Step 3
Create your folder and text file
Create a folder on your Desktop called DNS-Assignment.
Open Notepad.
Paste these hostnames, one per line:

google.com
microsoft.com
amazon.com
cloudflare.com

Save the file as servers.txt inside the DNS-Assignment folder.

Create your PowerShell script
Open a second Notepad window.
Paste this entire script:

param(
    [string]$Type,
    [string]$ListOfThings
)

foreach ($thing in Get-Content $ListOfThings)
{
    Resolve-DnsName $thing -Type $Type |
        Select-Object Name, IPAddress
}

Save it as dnslookup.ps1 inside the same folder.

Open PowerShell
Open Windows PowerShell.
Run this command (if your folder is on your Desktop):

cd "$HOME\Desktop\DNS-Assignment"

Press Enter.

Run your script
Run this command:

.\dnslookup.ps1 -Type A -ListOfThings .\servers.txt

Press Enter. You should see the hostnames and their IP addresses.


<img width="869" height="605" alt="image" src="https://github.com/user-attachments/assets/b85fd93f-04bc-4f09-8386-f056e978a161" />



<img width="596" height="248" alt="image" src="https://github.com/user-attachments/assets/5b8dceb4-fdde-4e12-9539-76e8b3a5f1d4" />

<img width="927" height="206" alt="image" src="https://github.com/user-attachments/assets/fb001bbd-2018-4dc4-9203-652d5e24e22e" />

## Step 4
 
