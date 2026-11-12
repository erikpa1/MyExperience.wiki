# Resources
Thanks to guys in:

https://www.youtube.com/watch?v=FYd0dMOKx3U&t=177s

# Domain controller configuration


# MIM roles

For mim roles you can install following roles to have them preinstalled with powershell in following file:

[MIM Users installation](./MIM/MIMAccountsCreate.md)

[Install2](https://github.com/erikpa1/MyExperience/wiki/MIMAccountsCreate)

Verify the result of users creation:

```powershell
Get-ADUser -Identity "_MIMAdmin" -Properties MemberOf |
    Select-Object SamAccountName,
        @{Name = "Groups"; Expression = {
            $_.MemberOf |
            ForEach-Object {
                (Get-ADGroup $_).Name
            }
        }}
```

To test specific group or groups:

```powershell
Get-ADGroupMember -Identity "MIMSyncAdmins"

# For multiple groups

Get-ADGroup -Filter 'Name -like "MIM*"' |
    ForEach-Object {
        Write-Host "`n$($_.Name)" -ForegroundColor Cyan
        Get-ADGroupMember -Identity $_
    }

```

On MIM server run:

```powershell
Add-LocalGroupMember `
    -Group "Administrators" `
    -Member "SANDBOX\_MIMAdmin"
```

# Domain controller (DC) configuration

1. Enable Advanced Features

<img width="500" alt="image" src="assets/mim-01.png" />

2. In your domain via properties find security and add your account "_MIMMA"

To add new user follow image below:

<img width="500" alt="image" src="assets/mim-02.png" />

Give user rights to "Replicating Directory Changes"

<img width="500" alt="image" src="assets/mim-03.png" />

It's important to press **Apply**

<img width="500" alt="image" src="assets/mim-04.png" />

3. Delegation of roles

To be hones, I have no idea where to click in the hierarchy. In tutorial of Trey Greenwell, he clicked on "Main office" which he has as his own "Organizational Unit", but it's probably something of his own creation...

<img width="500" alt="image" src="assets/mim-05.png" />


<img width="500" alt="image" src="assets/mim-06.png" />

<img width="500" alt="image" src="assets/mim-07.png" />

Trey selected following:

<img width="500" alt="image" src="assets/mim-08.png" />



# Basic vocabulary

Provisioning = decide/create the outbound connector object

Export = actually send the change to the connected system

## What is the MIM Metaverse ?

Think of the Metaverse (MV) as MIM Synchronization Service's **central identity database/model**.

You may have several connected systems:
- Active Directory
- HR database
- SQL database
- LDAP
- SAP
- CSV/file
- another directory

MIM doesn't normally synchronize an object directly from one system to another. Instead, the conceptual flow is:

```
HR -> Connector Space -> METAVERSE -> Connector Space -> Active Directory
```

The Metaverse contains MIM's unified representation of the identity.

### Connector Space vs Metaverse

This distinction is critical. Suppose you have an HR SQL database and Active Directory. MIM maintains a Connector Space (CS) for each Management Agent:

<img width="500" alt="image" src="assets/mim-09.png" />

The Connector Space represents objects as MIM sees them in a particular connected system.

## Security and Distribution Group

In Active Directory, both **Security Groups** and **Distribution Groups** can contain users, but they are intended for different purposes.

| | Security Group | Distribution Group |
|---|---|---|
| **Main purpose** | **Permissions / access control** | **Email distribution** |
| **Can assign folder permissions?** | ✅ Yes | ❌ No |
| **Can assign SharePoint permissions?** | ✅ Yes | ❌ No |
| **Can assign SQL/application permissions?** | ✅ Yes | ❌ No |
| **Can be email-enabled?** | ✅ Yes | ✅ Yes |
| **Used by Exchange/Outlook mailing lists?** | ✅ If mail-enabled | ✅ Yes |
| **Has a security SID?** | ✅ Yes | ❌ Not usable for permissions |


# First run configuration

Go for Tools/Options

<img width="500" alt="image" src="assets/mim-10.png" />

Configure:
- Enable Synchronization Rule Provisioning - **Provisioning** means, “When an object exists in the Metaverse, should MIM create a corresponding object in another Management Agent's Connector Space?”
- Enable Password Synchronization

<img width="794" height="626" alt="image" src="assets/mim-11.png" />

## Enable Synchronization Rule Provisioning

**Provisioning** means, “When an object exists in the Metaverse, should MIM create a corresponding object in another Management Agent's Connector Space?”

## Enable Password Synchronization

Enable Password Synchronization allows MIM Synchronization Service to participate in synchronizing password changes between connected systems, when appropriately configured and supported.

# MIM explanation

## Operations

Operations contain history of synchronizations which happened in the system.

<img width="500" alt="image" src="assets/mim-12.png" />

## Creation of management agent

They are a little agnets that connects data sources with identity manager. It takes data and sends data to data sources when data is modified in the data source like active directory. It will pull it into identity manager and when something changes what needs to go to active directory it`ll send it over to it.

<img width="500" alt="image" src="assets/mim-13.png" />


Process of moving data is caled **synchronization**.

There are 2 types of management agetns:
- call based - they use API function to import and export data
- file based - uses text file to move data

# First synchronization example

From tutorial:
- https://www.youtube.com/watch?v=FYd0dMOKx3U

## Agent creation

<img width="500" alt="image" src="assets/mim-14.png" />

<img width="500" alt="image" src="assets/mim-15.png" />

For selecting only specific container of influence:

<img width="500" alt="image" src="assets/mim-16.png" />

Select which object types you want to synchronize:

<img width="500" alt="image" src="assets/mim-17.png" />

Than you select what attributes you want to sync:

<img width="500" alt="image" src="assets/mim-18.png" />

In deprovisioning you can't check "stage a delete" because it will delete in AD.

<img width="500" alt="image" src="assets/mim-19.png" />


## Creation of MIM Service

(When claude installed it for myself automatically I did nothing.

<img width="903" height="222" alt="image" src="assets/mim-20.png" />

For manual install select **FIM service management agent**

<img width="500" alt="image" src="assets/mim-21.png" />

Enter the credentials.

<img width="500" alt="image" src="assets/mim-22.png" />

If you have problem with connection of database, test:

<img width="500" alt="image" src="assets/mim-23.png" />



# Tools and utilities

## Clear orphans

When deleting users there can be orphans visible. You can delete them by enabling in DC "View\Advanced Features" and than right clicking on properties.

<img width="500" alt="image" src="assets/mim-24.png" />

You will find something like "S-I-24141..."

<img width="500" alt="image" src="assets/mim-25.png" />

<img width="500" alt="image" src="assets/mim-26.png" />
