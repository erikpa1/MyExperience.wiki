## Restore old windows context menu:

Source: https://learn.microsoft.com/en-us/answers/questions/2287432/(article)-restore-old-right-click-context-menu-in

1. Call command

`reg.exe add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve`

2. Reset explorer

<img width="600" alt="image" src="https://github.com/user-attachments/assets/b9c6345b-e4b1-4db3-93f7-f90748175a5e" />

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

<img width="200" alt="image" src="https://github.com/user-attachments/assets/c45d5886-8917-47b2-94de-a85fc16595ed" />

# Stop all non microsoft services

Win + R
msconfig

<img width="580" height="392" alt="image" src="https://github.com/user-attachments/assets/4ef96945-a700-4bc5-aeba-ef54a03521ff" />

# Windows animations performance

Win + R

sysdm.cpl

<img width="470" height="514" alt="image" src="https://github.com/user-attachments/assets/f62a0f06-b930-4c0f-8dc9-309cee3c99fc" />

<img width="467" height="619" alt="image" src="https://github.com/user-attachments/assets/7db54fc0-75b9-40af-8b4d-3b009becb898" />




