
# Install global path

```
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
```

# Finder

## Show hidden files

```
defaults write com.apple.finder AppleShowAllFiles -bool true
killall Finder
```

## Clang not working

Symbol not found: _XPCTypeBool

Link: https://note.com/yohey_mk/n/n35e7f61462d0?hl=en

Reinstall Xcode

```
sudo rm -rf /Library/Developer/PrivateFrameworks/CoreDevice.framework
```
Reopen XCode


Windows like keyboard layout:

<img width="746" height="478" alt="image" src="https://github.com/user-attachments/assets/6f5472e0-b688-4e2b-8519-072d103ab230" />

MacBook keyboard like windows:

<img width="1490" height="1036" alt="image" src="https://github.com/user-attachments/assets/fd92177b-b164-4b57-9015-3c1937531845" />

