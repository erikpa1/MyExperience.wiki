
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
