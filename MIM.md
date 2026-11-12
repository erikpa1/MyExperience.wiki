
# TODO Tasks

* test synchronization from AD to metaverse
* test synchronization to another SQL database.
* test mapping of attributes

# Resources
Thanks to guys in:

https://www.youtube.com/watch?v=FYd0dMOKx3U&t=177s


# Installation

Personally I installed MIM and all requirements via Claude Code. with prompt. As I developed my own MIM portal I didn't need Sharepoint. But it installed on Windows Server 2022 very well. (Claude fixed everything it needed)

```claude
Instal MIM and MIM synchronization service on this VM. Do everything necessary, your accounts to use are:
_MIMMA
_MIMSyncService

their password is [ENTER_YOUR_PASSWORD_HERE]
```

For powershell you will have to enable execution policy:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine
Get-ExecutionPolicy -List
```


# Domain controller configuration

# MIM roles

For mim roles you can install following roles to have them preinstalled with powershell in following file:



[MIM Users installation](https://github.com/erikpa1/MyExperience/wiki/MIMAccountsCreate)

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

## Synchronization statics

### Projections

Projection is a creation inside of the metaverse.

<img width="500" alt="image" src="MIM/Projection.png" />

### Filtered Disconnectors

Disconnectors is list of objects which are ignored (for example you want to ignore Administrator account)

You can add them with following:

<img width="500" alt="image" src="MIM/Disconnectors1.png" />

After id add new and you will have to add UID of the user as exclusion.

<img width="500" alt="image" src="MIM/Disconnectors2.png" />

<img width="500" alt="image" src="MIM/Disconnectors.png" />

User UID was found in full import alternative. For yet I wasn't trying to figure out where I will find it without this one in the statistics.

<img width="500" alt="image" src="MIM/Disconnectors3.png" />

## Connectors with Flow Updates

In Microsoft Identity Manager (MIM) Synchronization Service, Connectors with Flow Updates refers to connector-space objects whose attribute values were changed by synchronization and now have pending updates that need to be exported to a connected system.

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

## Run profiles

Run profiles are steps which are run. You can have 2 profiles to do import and export. It tells what operation Management agent should accomplish.

<img width="500" alt="image" src="assets/mim-27.png" />

You can than choose step type.

<img width="500" alt="image" src="assets/mim-28.png" />

## Metaverse designer

In column import you can see how many import flows attributes have.

<img width="500" alt="image" src="MIM/MataverseDesigner1.png" />

### Attribute Flow Precedence

If multiple connected data sources can supply a value for the same Metaverse attribute, which source wins?

<img width="500" alt="image" src="MIM/Precedence.png" />

In the case of Full synchronization is going to look for precedence.

# Synchronization rules

Known as declarative provisioning. Types of provisioning:

- code based
- declarative
- non-declarative

Rules says what objects are synchronized and what attributes of those objects are synchronized to and from Identity Manager.

<img width="500" alt="image" src="MIM/MIMPortal/PortalSynchronizationRules.png" />

## Metaverse Search

Here you can search users based on database and rules you want.

<img width="500" alt="image" src="MIM/MetaSearch1.png" />

### Preview generation

In connectors you can check how import will look like, and what's new.

<img width="500" alt="image" src="MIM/MetaSearch2.png" />

After generate preview, you can see how import looks like and if the values are non changed.

<img width="500" alt="image" src="MIM/MetaSearch3.png" />

TODO!! - i changed my name in AD and it's not in full synchronization. I need to check and consult that.

# MIMWAL

Stands for **Microsoft Identity Management Workflow Activity Library**

It's extension library like for example for UUID4 generation of unique objects.


# Tools and utilities

## Clear orphans

When deleting users there can be orphans visible. You can delete them by enabling in DC "View\Advanced Features" and than right clicking on properties.

<img width="500" alt="image" src="assets/mim-24.png" />

You will find something like "S-I-24141..."

<img width="500" alt="image" src="assets/mim-25.png" />

<img width="500" alt="image" src="assets/mim-26.png" />
