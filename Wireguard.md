# Ubuntu

To install Wireguard you have to split between server and clients.

## Server installation 

First install wireguard:

```bash
sudo apt install wireguard
```

Generate private keys:

```bash
sudo wg genkye > private # Different file name says "Consider setting the umask to 077 and trying again." (did nothing)

cat private

wg pubKey < private # prints public key

# if you want to save use>

wg pubkey < private > public


```



