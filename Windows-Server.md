# Installation of domain

## Instllation on domain server:


To domain server you can use UI or powershell.

Via UI use "Add Roles and Features" 

<img width="700" alt="image" src="https://github.com/user-attachments/assets/4c96436c-a98a-4a89-9c9f-837d21b39063" />

For powershell this is script which should work:

```powershell
#Requires -RunAsAdministrator

$DomainName = "sandbox.local"
$NetBIOSName = "SANDBOX"

Write-Host "Installing Active Directory Domain Services..." -ForegroundColor Cyan

Install-WindowsFeature `
    -Name AD-Domain-Services `
    -IncludeManagementTools

Import-Module ADDSDeployment

$DSRMPassword = Read-Host `
    "Enter Directory Services Restore Mode password" `
    -AsSecureString

Write-Host "Creating the $DomainName forest..." -ForegroundColor Cyan
Write-Host "The server will restart automatically." -ForegroundColor Yellow

Install-ADDSForest `
    -DomainName $DomainName `
    -DomainNetbiosName $NetBIOSName `
    -InstallDNS `
    -SafeModeAdministratorPassword $DSRMPassword `
    -Force
```

* for VM you will probably need also static IP on VirtualBox to access items.

Probably you will need enable ExecutionPolicy

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
```

Restart PC under new name and domain

```
SANDBOX\Administrator
```

To check if domain is ok use:

```powershell
Get-ADDomain
Get-ADForest
Get-ADDomainController
```

Now you maybe want to use static IP adress to that server in local network:

```powershell
Get-NetAdapter
Get-DnsClientServerAddress -AddressFamily IPv4

Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ServerAddresses "192.168.1.10"
```

## Install on client server

For client you have to do multiple steps to impelment

### Networking

For another Windows Server or Windows PC to join your sandbox.local domain, the most important requirement is DNS: the client must use your Domain Controller's IP address as its DNS server. Do **not use** 8.8.8.8 as the client's primary DNS!

Probably you will have to add sandbox.local to hosts file and make yourself DNS server!

```powershell
# Open
C:\Windows\System32\drivers\etc\hosts

ipconfig /flushdns
```

# Restart DNS
ipconfig /flushdns

```


```powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ServerAddresses "192.168.1.10"

# Verify it
Get-DnsClientServerAddress -InterfaceAlias "Ethernet"

# Check if DNS can be resolved
Resolve-DnsName sandbox.local
nslookup sandbox.local
```

### Join the domain

```powershell
$Credential = Get-Credential "SANDBOX\Administrator"

Add-Computer `
    -DomainName "sandbox.local" `
    -Credential $Credential `
    -Restart
```

Restart the VM and sign in under domain account. You can check with commands

```powershell
whoami
```

Or another way

```powershell
(Get-CimInstance Win32_ComputerSystem) |
    Select-Object Name, Domain, PartOfDomain
```

Ouptut should be something like this:

```sandbox
Name        Domain          PartOfDomain
----        ------          ------------
MIMSERVER   sandbox.local   True
```

# DHCP 

(Dynamic Host Configuration Protocol)

Resources:
- https://www.youtube.com/watch?v=LmdIpjsfN3E&list=PLYogJ_kxL1wTesq-vNxEc8tjDOHvszeWf&index=16&pp=iAQB
- https://www.youtube.com/watch?v=M1Eybo_IUnA&list=PLYogJ_kxL1wTesq-vNxEc8tjDOHvszeWf&index=17

For domain networks it's good practice to have DHCP disabled on the router and companies have DHCP server installed on their Windows servers. Via server roles (simmilar step as creating domain server). This server has to be turned ON nonstop - without every device on the network will have problems to obtain and get an IP address.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/16b17fda-f2bd-4800-abce-0d4625ebd8e3" />

## WINS Server

A WINS server stands for Windows Internet Name Service. It is an older Microsoft networking service that translates NetBIOS computer names → IP addresses.

## DORA

**D**iscover, **O**ffer, **R**equest, **A**cknowledgment

- client sends DHCP discover to entire network

## When use static IP

- DNS servers
- Domain Controllers
- Printers / Scanners
- Any server providing a service

There is also advantage in using static IP in the case that DHCP server is down, so PC don't lose network connectivity.


