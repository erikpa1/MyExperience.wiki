# Resources
Thanks to guys in:

https://www.youtube.com/watch?v=FYd0dMOKx3U&t=177s

# Domain controller configuration


# MIM roles

For mim roles you can install following roles to have them preinstalled:

```powershell
#Requires -RunAsAdministrator

Import-Module ActiveDirectory -ErrorAction Stop

$Domain = Get-ADDomain
$DomainDN = $Domain.DistinguishedName
$DomainDNS = $Domain.DNSRoot

$ServiceAccountsOUName = "Service Accounts"
$MIMAccountsOUName = "MIM Accounts"
$MIMGroupsOUName = "MIM Groups"

$ServiceAccountsOU = "OU=$ServiceAccountsOUName,$DomainDN"
$MIMAccountsOU = "OU=$MIMAccountsOUName,$ServiceAccountsOU"
$MIMGroupsOU = "OU=$MIMGroupsOUName,$DomainDN"

Write-Host "Domain: $DomainDNS" -ForegroundColor Cyan
Write-Host "Creating MIM organizational units..." -ForegroundColor Cyan

function Ensure-OrganizationalUnit {
    param (
        [Parameter(Mandatory)]
        [string]$Name,

        [Parameter(Mandatory)]
        [string]$Path
    )

    $DistinguishedName = "OU=$Name,$Path"

    $ExistingOU = Get-ADOrganizationalUnit `
        -Identity $DistinguishedName `
        -ErrorAction SilentlyContinue

    if (-not $ExistingOU) {
        New-ADOrganizationalUnit `
            -Name $Name `
            -Path $Path `
            -ProtectedFromAccidentalDeletion $true

        Write-Host "Created OU: $DistinguishedName" -ForegroundColor Green
    }
    else {
        Write-Host "OU already exists: $DistinguishedName" `
            -ForegroundColor DarkYellow
    }
}

Ensure-OrganizationalUnit `
    -Name $ServiceAccountsOUName `
    -Path $DomainDN

Ensure-OrganizationalUnit `
    -Name $MIMAccountsOUName `
    -Path $ServiceAccountsOU

Ensure-OrganizationalUnit `
    -Name $MIMGroupsOUName `
    -Path $DomainDN

$AccountPassword = Read-Host `
    "Enter the initial password for the MIM accounts" `
    -AsSecureString

$MIMUsers = @(
    @{
        SamAccountName = "_MIMAdmin"
        DisplayName    = "MIM Installation Administrator"
        Description    = "Account used to install and administer MIM"
    },
    @{
        SamAccountName = "_MIMSync"
        DisplayName    = "MIM Synchronization Service"
        Description    = "Service account for MIM Synchronization Service"
    },
    @{
        SamAccountName = "_MIMService"
        DisplayName    = "MIM Service"
        Description    = "Service account for MIM Service"
    },
    @{
        SamAccountName = "_MIMMA"
        DisplayName    = "MIM Management Agent"
        Description    = "Account used by the MIM Service management agent"
    },
    @{
        SamAccountName = "_MIMSSPR"
        DisplayName    = "MIM SSPR"
        Description    = "Account for MIM password registration and reset"
    },
    @{
        SamAccountName = "_MIMPool"
        DisplayName    = "MIM Application Pool"
        Description    = "Application pool identity for MIM web components"
    },
    @{
        SamAccountName = "_SharePoint"
        DisplayName    = "SharePoint Service"
        Description    = "Service account for the MIM SharePoint environment"
    },
    @{
        SamAccountName = "_SQLService"
        DisplayName    = "SQL Server Service"
        Description    = "Service account for SQL Server"
    }
)

foreach ($MIMUser in $MIMUsers) {
    $SamAccountName = $MIMUser.SamAccountName
    $ExistingUser = Get-ADUser `
        -Filter "SamAccountName -eq '$SamAccountName'" `
        -ErrorAction SilentlyContinue

    if (-not $ExistingUser) {
        New-ADUser `
            -Name $SamAccountName `
            -SamAccountName $SamAccountName `
            -UserPrincipalName "$SamAccountName@$DomainDNS" `
            -DisplayName $MIMUser.DisplayName `
            -Description $MIMUser.Description `
            -Path $MIMAccountsOU `
            -AccountPassword $AccountPassword `
            -Enabled $true `
            -PasswordNeverExpires $true `
            -CannotChangePassword $false `
            -ChangePasswordAtLogon $false

        Write-Host "Created user: $SamAccountName" -ForegroundColor Green
    }
    else {
        Write-Host "User already exists: $SamAccountName" `
            -ForegroundColor DarkYellow
    }
}

$MIMGroups = @(
    @{
        Name = "MIMSyncAdmins"
        Description = "Administrators of MIM Synchronization Service"
    },
    @{
        Name = "MIMSyncOperators"
        Description = "Operators of MIM Synchronization Service"
    },
    @{
        Name = "MIMSyncJoiners"
        Description = "Joiner role for MIM Synchronization Service"
    },
    @{
        Name = "MIMSyncBrowse"
        Description = "Read-only browsing role for MIM Synchronization Service"
    },
    @{
        Name = "MIMSyncPasswordReset"
        Description = "WMI password management role for MIM Sync"
    },
    @{
        Name = "MIMServiceAdmins"
        Description = "Administrators of MIM Service"
    },
    @{
        Name = "MIMPortalUsers"
        Description = "Users allowed to access the MIM Portal"
    }
)

foreach ($MIMGroup in $MIMGroups) {
    $GroupName = $MIMGroup.Name
    $ExistingGroup = Get-ADGroup `
        -Filter "SamAccountName -eq '$GroupName'" `
        -ErrorAction SilentlyContinue

    if (-not $ExistingGroup) {
        New-ADGroup `
            -Name $GroupName `
            -SamAccountName $GroupName `
            -GroupCategory Security `
            -GroupScope Global `
            -Path $MIMGroupsOU `
            -Description $MIMGroup.Description

        Write-Host "Created group: $GroupName" -ForegroundColor Green
    }
    else {
        Write-Host "Group already exists: $GroupName" `
            -ForegroundColor DarkYellow
    }
}

Write-Host "Adding _MIMAdmin to MIM groups..." -ForegroundColor Cyan

foreach ($MIMGroup in $MIMGroups) {
    $GroupName = $MIMGroup.Name

    $IsMember = Get-ADGroupMember `
        -Identity $GroupName `
        -Recursive |
        Where-Object {
            $_.SamAccountName -eq "_MIMAdmin"
        }

    if (-not $IsMember) {
        Add-ADGroupMember `
            -Identity $GroupName `
            -Members "_MIMAdmin"

        Write-Host "Added _MIMAdmin to $GroupName" -ForegroundColor Green
    }
    else {
        Write-Host "_MIMAdmin is already in $GroupName" `
            -ForegroundColor DarkYellow
    }
}

Write-Host ""
Write-Host "MIM account and group creation completed." `
    -ForegroundColor Green

Write-Host ""
Write-Host "Created users:" -ForegroundColor Cyan

Get-ADUser `
    -SearchBase $MIMAccountsOU `
    -Filter * |
    Select-Object Name, SamAccountName, Enabled |
    Sort-Object SamAccountName |
    Format-Table -AutoSize

Write-Host "MIM groups and members:" -ForegroundColor Cyan

foreach ($MIMGroup in $MIMGroups) {
    Write-Host ""
    Write-Host $MIMGroup.Name -ForegroundColor Yellow

    Get-ADGroupMember -Identity $MIMGroup.Name |
        Select-Object Name, SamAccountName, ObjectClass |
        Format-Table -AutoSize
}
```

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



