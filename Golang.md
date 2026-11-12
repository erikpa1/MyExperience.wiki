### Build fo Linux - Legacy


### Build for Mac on Windows


### pkgsite documentation


Mac OS installation

```
go install golang.org/x/pkgsite/cmd/pkgsite@latest
echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.zshrc
source ~/.zshrc
```

<img width="1129" height="813" alt="image" src="assets/golang-01.png" />

# Windows firewall

For temporary build directory to put under firewall use:

```
setx GOTMPDIR C:\gotmp
```

