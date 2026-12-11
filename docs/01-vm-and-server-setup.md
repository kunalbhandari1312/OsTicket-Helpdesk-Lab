# Step 1: VM and server setup

## Goal

A small Ubuntu Server virtual machine that will host osTicket.

## Suggested VM settings

| Setting | Value |
|---|---|
| Software | VirtualBox |
| OS | Ubuntu Server, current LTS release (download the ISO from ubuntu.com) |
| RAM | 2 GB (4 GB is more comfortable) |
| CPU | 2 cores |
| Disk | 20 GB, dynamically allocated |
| Network | Bridged adapter, or NAT with a port forward from host port 8080 to guest port 80 |

## Steps

1. Create a new VM in VirtualBox with the settings above and mount the Ubuntu Server ISO.
2. Install Ubuntu Server with the defaults. Create a user and, if offered, install the OpenSSH server.
3. Log in and update the system:
   ```
   sudo apt update && sudo apt upgrade -y
   ```
4. Find the VM's IP address:
   ```
   ip a
   ```
5. Take a VirtualBox snapshot named `clean-ubuntu`. If a later step breaks, you can return to this point.

## Evidence to capture

- VirtualBox settings screen for the VM (name, RAM, CPU, disk, network)
- Ubuntu login screen or `ip a` output (hide anything private)

Save screenshots in `assets/screenshots/01-vm-setup/`.

## Alternative

A free-tier cloud VM also works. Check the provider's current free offer before relying on it.
