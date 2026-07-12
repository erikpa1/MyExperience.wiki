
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