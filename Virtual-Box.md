# Problems

## Windows Server 2022

### Freezing

In the case you VM is often freezing try:

- Disable Host Hyper-V / Windows Hypervisor Platform: If your host OS (Windows 10/11) has Hyper-V enabled, VirtualBox fights for hardware virtualization control, causing severe lag or complete freezes.
- Open Command Prompt as Administrator and run:cmd

```
bcdedit /set hypervisorlaunchtype off
Use code with caution.
```

- Reboot your host PC.
- Alternatively, turn off Windows features like Hyper-V, Virtual Machine Platform, and Windows Hypervisor Platform in Control Panel > Programs and Features > Turn Windows features on or off.

- Change the Chipset to ICH9 or **PIIX3**: In VirtualBox, go to the VM's Settings > System > Motherboard, and change the Chipset from ICH9 or default to ICH9 or PIIX3 depending on what state it is in, or switch the Baseboard/CPU settings

- Set Host GPU to High Performance: If your host is Windows 10/11, search for Graphics Settings, browse for VirtualBox.exe and VirtualBoxVM.exe, and set their GPU preference to High performance
