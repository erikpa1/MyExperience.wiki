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

<img width="500" alt="image" src="https://github.com/user-attachments/assets/64e278b3-6864-4406-81f0-22768e4f1de8" />

2. In your domain via properties find security and add your account "_MIMMA"

To add new user follow image below:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/0fffbd24-726d-4af6-aa1e-dd8f2debb266" />

Give user rights to "Replicating Directory Changes"

<img width="500" alt="image" src="https://github.com/user-attachments/assets/a4a928d8-e292-442f-96fe-1591b78198a7" />

It's important to press **Apply**

<img width="500" alt="image" src="https://github.com/user-attachments/assets/f9edd031-75d2-4220-bfe9-474556223613" />

3. Delegation of roles

To be hones, I have no idea where to click in the hierarchy. In tutorial of Trey Greenwell, he clicked on "Main office" which he has as his own "Organizational Unit", but it's probably something of his own creation...

<img width="500" alt="image" src="https://github.com/user-attachments/assets/f475ac8e-b060-4a49-ade6-b7b7826bbe24" />


<img width="500" alt="image" src="https://github.com/user-attachments/assets/d4b94c75-49f1-439c-8a2c-ffcd4128e4dd" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/b81c54b7-78a2-41a8-985e-21bd7b0fbfb9" />

Trey selected following:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c3b78c42-cb3e-44e9-a1e4-cb19da0f680f" />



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

<img width="500" alt="image" src="https://github.com/user-attachments/assets/d10edced-e690-4161-9c50-651747bb5c3b" />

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

<img width="500" alt="image" src="https://github.com/user-attachments/assets/1fae057f-ab6d-4558-aa2d-5cc570392a32" />

Configure:
- Enable Synchronization Rule Provisioning - **Provisioning** means, “When an object exists in the Metaverse, should MIM create a corresponding object in another Management Agent's Connector Space?”
- Enable Password Synchronization

<img width="794" height="626" alt="image" src="https://github.com/user-attachments/assets/bf3e1270-985e-42d7-a217-86f983c58263" />

## Enable Synchronization Rule Provisioning

**Provisioning** means, “When an object exists in the Metaverse, should MIM create a corresponding object in another Management Agent's Connector Space?”

## Enable Password Synchronization

Enable Password Synchronization allows MIM Synchronization Service to participate in synchronizing password changes between connected systems, when appropriately configured and supported.

# MIM explanation

## Operations

Operations contain history of synchronizations which happened in the system.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/ad333f23-a792-46c7-97b1-409bac0ce70a" />

## Creation of management agent

They are a little agnets that connects data sources with identity manager. It takes data and sends data to data sources when data is modified in the data source like active directory. It will pull it into identity manager and when something changes what needs to go to active directory it`ll send it over to it.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/131d4df5-e210-4fe5-b7ee-77f393114725" />


Process of moving data is caled **synchronization**.

There are 2 types of management agetns:
- call based - they use API function to import and export data
- file based - uses text file to move data

# First synchronization example

From tutorial:
- https://www.youtube.com/watch?v=FYd0dMOKx3U

## Agent creation

<img width="500" alt="image" src="https://github.com/user-attachments/assets/e2ec273e-82c7-47cd-a831-5ab9188a1790" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/326b9d33-dc76-4cde-ab76-ed677e832d47" />

For selecting only specific container of influence:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/79d30953-28f4-4aa8-a96a-2108de821b4d" />

Select which object types you want to synchronize:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/3989b82b-1f64-4f8b-a75a-5b913f742911" />

Than you select what attributes you want to sync:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/77e60693-eba1-43fc-ba8b-17c334052147" />

In deprovisioning you can't check "stage a delete" because it will delete in AD.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/5b628a33-7da5-4834-b176-1c7ad32109e0" />


## Creation of MIM Service

(When claude installed it for myself automatically I did nothing.

<img width="903" height="222" alt="image" src="https://github.com/user-attachments/assets/d909ee6a-77b2-48f8-abf9-ba6e30ff35df" />

For manual install select **FIM service management agent**

<img width="500" alt="image" src="https://github.com/user-attachments/assets/6b3d02df-fa32-4eb7-adbe-87e8a58b7945" />

Enter the credentials.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/79cd2f8a-e1e9-4b5d-812b-eb8620f388ce" />

If you have problem with connection of database, test:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/bb6849da-50d7-457c-bdd5-a32bed3f2504" />



# Tools and utilities

## Clear orphans

When deleting users there can be orphans visible. You can delete them by enabling in DC "View\Advanced Features" and than right clicking on properties.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c9b468ac-1c92-4c21-8e94-0259ba78794a" />

You will find something like "S-I-24141..."

<img width="500" alt="image" src="https://github.com/user-attachments/assets/cb3eab8b-5d27-4977-96b3-c2e985b8da77" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/76947f08-0779-45f4-96f7-426a26b1cb18" />



