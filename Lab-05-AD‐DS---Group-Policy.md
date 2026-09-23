# Objectives
- Create an Organizational Unit (OU) in my domain
- Create a group policy that enforces different options
- Apply new settings to groups & computers in new OU

## Steps

### Step 1: OU Structure Creation
- Navigate to AD users and computers

<img width="393" height="181" alt="image" src="https://github.com/user-attachments/assets/93ddc8ce-6fc7-44a6-a146-cfbcc574bdb8" />

- right click on domain (aidan.local) > New > OU
- name is sys255, then repeat steps on sys255 folder to create Accounts, Computers, and Groups

<img width="633" height="429" alt="image" src="https://github.com/user-attachments/assets/eeb911bd-ff07-4bf5-a81a-11a50680c06c" />

<img width="149" height="89" alt="image" src="https://github.com/user-attachments/assets/4f654f9b-1c72-4e0f-b0ae-d700c79880ec" />

### Step 2: Create Users and Groups

- right click on accounts > New > User x3 for Bob Alice and Charlie

<img width="591" height="302" alt="image" src="https://github.com/user-attachments/assets/7d86d66c-606d-49e5-9985-8a09bee93dd7" />

- Alice: usr: alice@aidan.local pw: overdress-fedora6-poking
- Bob: usr: bob@aidan.local pw: overdress-fedora6-poking
- Charlie: user: charlie@aidan.local pw: overdress-fedora6-poking

- drag wks01 from aidan.local\computers folder into the SYS255\computers\OU

<img width="675" height="316" alt="image" src="https://github.com/user-attachments/assets/175661ca-42a5-4790-b87a-afc580662e77" />
<img width="462" height="205" alt="image" src="https://github.com/user-attachments/assets/2177509b-e606-40d0-ab02-2bfa43a47c79" />

- Create a new group inside sys255/groups only add alice and bob NOT charlie

<img width="482" height="396" alt="image" src="https://github.com/user-attachments/assets/98af07b7-b21e-4103-9da0-dbc39433e2f8" />
<img width="568" height="304" alt="image" src="https://github.com/user-attachments/assets/7fcb0177-268d-42ed-b446-2dab814d81af" />
<img width="487" height="546" alt="image" src="https://github.com/user-attachments/assets/72927057-2289-47d6-b11e-b64b4e6be71b" />

### Step 3: Creating a User Policy

- Navigate to Group Policy Management

<img width="337" height="360" alt="image" src="https://github.com/user-attachments/assets/31263f06-2a09-499b-872b-94849108407f" />

- right click SYS255 folder > create a GPO in this domain, link it here

- add previously created group (custom-desktop) to the security filter

<img width="814" height="448" alt="image" src="https://github.com/user-attachments/assets/4e403511-d9a5-4aac-8fb6-65cc775e73a7" />
<img width="534" height="148" alt="image" src="https://github.com/user-attachments/assets/3f533de6-a8a2-4f8f-9dd6-aa493194bd29" />

- next remove authenticated users from security filtering

- add domain computers to security filtering

<img width="813" height="410" alt="image" src="https://github.com/user-attachments/assets/623dbe9a-b484-4ac3-8a44-01454c5baceb" />
<img width="555" height="150" alt="image" src="https://github.com/user-attachments/assets/48e2ef90-9a25-4f1f-b339-bbfa613b99dc" />

- navigate to delegation > advanced > uncheck apply group policy, select deny

<img width="223" height="55" alt="image" src="https://github.com/user-attachments/assets/aa603c15-f1ab-4bea-84bc-b7ea3aff944d" />
<img width="377" height="470" alt="image" src="https://github.com/user-attachments/assets/e5767fc9-8a27-4642-9207-edeaa4513c58" />

- sys255-desktop > edit..

<img width="415" height="365" alt="image" src="https://github.com/user-attachments/assets/26633ae4-cb79-42e2-9bf1-f584f1bcf8c8" />

### Step 4: Nuking the Recycling Bin (user policy)

- Group Policy Management Editor > User Configuration > Policies > Administrative Templates:... > Desktop > remove recycle bin icon

<img width="824" height="467" alt="image" src="https://github.com/user-attachments/assets/f30404d0-4968-4d5f-8a76-6f389f067381" />

- double click remove recylce bin icon, then enable it

<img width="699" height="194" alt="image" src="https://github.com/user-attachments/assets/8f38a16d-9beb-4568-bd1e-428aaa15f95e" />

- changes can be seen when I log into alice's account and see the recycle bin removed and: 

<img width="668" height="810" alt="image" src="https://github.com/user-attachments/assets/6603b458-d531-433b-ac7a-f090d40b3c1c" />

### Step 5: Creating a Computer Policy: Disable Last Login (coomputer policy)

- navigate to group policy management (seen above)
- create a GPO inside sys255 > computers > name it DisableLastLogin

<img width="538" height="340" alt="image" src="https://github.com/user-attachments/assets/31c12f13-5199-4c01-b4d2-ee5a5dc04d73" />

- DisableLastLogin > Security Filtering > remove Authenticated users > add Domain Computers

<img width="779" height="537" alt="image" src="https://github.com/user-attachments/assets/e90d7ff4-1575-4526-8082-17a2740a92fa" />

- right click DisableLastLogin > edit.. > Computer Config > Policies > Windows Settings > Security Settings > Local Policies > Security Options > enable Interactive logon: dont display last signed-in

<img width="971" height="591" alt="image" src="https://github.com/user-attachments/assets/4940d465-4ba1-407f-aa39-1c665b56ec28" />
<img width="370" height="212" alt="image" src="https://github.com/user-attachments/assets/9fddd740-b2e0-4df7-aefc-5d882084eda8" />

-now we can see it when I run the command gpupdate /force > gpresult /scope computer /r

<img width="592" height="645" alt="image" src="https://github.com/user-attachments/assets/65f5bf76-9966-49e5-b94b-f0b058ca4c33" />





## Issues 



## Commands Used
- gpupdate /force
- gpresult /r
- gpresult /scope computer /r

- user vs computer policy: User policies apply when a user is logged on, whil computer policies are applies before login and affect every user on the system