## Restore old windows context menu:

Source: https://learn.microsoft.com/en-us/answers/questions/2287432/(article)-restore-old-right-click-context-menu-in

1. Call command

`reg.exe add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve`

2. Reset explorer

<img width="600" alt="image" src="assets/windows-01.png" />

3. Golang defender exclusion:

`Add-MpPreference -ExclusionPath "C:\Users\<user>\AppData\Local\Temp\go-build*"`

Prevent Screen Lock

```
HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\Personalization
NoLockScreen 1
```

Disable Password on Wake/Lock

```
HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Power\PowerSettings\0e796bdb-100d-47d6-a2d5-f7d2daa51f51
ACSettingIndex 0
DCSettingIndex 0
```

# God mode

For creation of folder rename the folder to **GodMode.{ED7BA470-8E54-465E-825C-99712043E01C}**

<img width="200" alt="image" src="assets/windows-02.png" />

# Stop all non microsoft services

Win + R
msconfig

<img width="580" height="392" alt="image" src="assets/windows-03.png" />

# Windows animations performance

Win + R

sysdm.cpl

<img width="470" height="514" alt="image" src="assets/windows-04.png" />

<img width="467" height="619" alt="image" src="assets/windows-05.png" />




