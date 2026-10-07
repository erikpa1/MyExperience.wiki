

# SSH port forwarding

## Basic connection commands

```
ssh -N -L 18789:127.0.0.1:18789 <username>@<device.ip>

#For custom port

ssh -p <non22port> -N -L 18789:127.0.0.1:18789 <username>@<device.ip>

```

### -N

-N tells SSH not to run any remote command or open a shell. You only get the connection, which is all a tunnel needs. Without it you'd also land in a shell on the VM. The terminal just sits there while the tunnel is open; Ctrl+C closes it.

### -L

-L sets up local port forwarding, in the format localPort:targetHost:targetPort. So -L 27018:localhost:27017 means connections to port 27018 on your machine travel through the SSH connection and come out on the VM, going to localhost:27017. Here localhost is resolved on the VM, not on your PC, so it points to the Mongo instance running there.
