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






