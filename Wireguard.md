# Ubuntu

Tutorial from:

https://www.wireguard.com/quickstart/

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

# Continue network configuration:

ip link add wg0 type wireguard
ip addr add 10.0.0.1/24 dev wg0
wg set wg0 private-key ./private
ip link set wg0 up
```

-dev means **debice** it doesn't mean developer



To check if everything is ok you can call:

```bash
ip link show wg0          # interface exists, state UP
ip addr show dev wg0      # 10.0.0.1/24 assigned
wg show wg0               # public key, listening port, peers
```

## Client installation

On client side call commands:

```bash
ip link add wg0 type wireguard
ip addr add 10.0.0.2/24 dev wg0 
wg set set wg0 up 
ip addr
```



