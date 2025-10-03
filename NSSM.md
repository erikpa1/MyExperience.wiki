Installation of service:

```
nssm install
```

Default %LOCALAPPDATA% path for windows:
```
C:\Windows\System32\config\systemprofile\AppData\Local
```

Override command:
```
nssm set <youAppName> AppEnvironmentExtra LOCALAPPDATA=C:\ProgramData
```
