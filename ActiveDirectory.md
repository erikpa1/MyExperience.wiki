
# Basic vocabulary

**SID** - In Active Directory (AD), SID means **Security Identifier**. Think of a SID as the permanent internal ID Windows uses to identify a user, computer, or security group. In manipulation with for example with MIM you can find this attribute as **objectSid**.

# Powershell scripts

## Get-AdUser

For listing all users and filter them in multiple ways.

```powershell
Get-AdUser -filter *
```

<img width="500" alt="image" src="ActiveDirectory/AD2.png" />


For selecting all SID of active user:

```powershell
Get-AdUser -filter * | select sid
```

<img width="500" alt="image" src="ActiveDirectory/AD1.png" />

Work more with commands and variables:

```powershell
$u = Get-AdUser -filter * | select -last 1
$u.SID
$u.SID.Value
$u.SID.AccountDomainSid
$u.SID.AccountDomainSid.AccountDomainSid # This can go infinite
$u.SID.AccountDomainSid.value
```
