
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

# Make MacOs like a windows

## Windows like keyboard layout:

When you have windwos keyboard I think layout should look like this:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/6f5472e0-b688-4e2b-8519-072d103ab230" />

MacBook keyboard like windows:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/fd92177b-b164-4b57-9015-3c1937531845" />

# Brew

## Brew services

```
brew services list                 # all services
sudo brew services list            # services running as root
brew services info <name>          # details for one service
brew services info --all           # details for all
brew services start|stop|restart <name>
```

### Mongo DB as service

```
brew services stop mongodb-community@7.0
```



