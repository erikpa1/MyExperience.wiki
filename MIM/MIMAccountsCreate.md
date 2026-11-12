
Poweshell script to create domain users needed for MIM.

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
