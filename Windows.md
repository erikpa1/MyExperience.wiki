## Restore old windows context menu:

Source: https://learn.microsoft.com/en-us/answers/questions/2287432/(article)-restore-old-right-click-context-menu-in

1. Call command

`reg.exe add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve`

2. Reset explorer

<img width="600" alt="image" src="https://github.com/user-attachments/assets/b9c6345b-e4b1-4db3-93f7-f90748175a5e" />

3. Golang defender exclusion:

`Add-MpPreference -ExclusionPath "C:\Users\<user>\AppData\Local\Temp\go-build*"`