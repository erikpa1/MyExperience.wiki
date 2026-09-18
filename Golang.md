### Build fo Linux - Legacy


### Build for Mac on Windows


### pkgsite documentation


Mac OS installation

```
go install golang.org/x/pkgsite/cmd/pkgsite@latest
echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.zshrc
source ~/.zshrc
```

<img width="1129" height="813" alt="image" src="https://github.com/user-attachments/assets/a839984a-f1c6-41a1-bfbf-38a4e462757a" />

# Windows firewall

For temporary build directory to put under firewall use:

```
setx GOTMPDIR C:\gotmp
```

