# Step 1: VM and server setup

## Goal

A small Ubuntu Server virtual machine that will host osTicket.

## Suggested VM settings

| Setting | Value |
|---|---|
| Software | VirtualBox |
| OS | Ubuntu Server, current LTS release |
| RAM | 2 GB |
| CPU | 2 cores |
| Disk | 20 GB, dynamically allocated |
| Network | Bridged adapter |

## Steps

1. Create a new VM in VirtualBox with the settings above and mount the Ubuntu Server ISO.
   ![Save screenshots in](../assets/screenshots/01-vm-setup/01-virtualbox-vm-details.png)

   ![Save screenshots in](../assets/screenshots/01-vm-setup/02-vm-hardware-settings.png)

   ![Save screenshots in](../assets/screenshots/01-vm-setup/03-vm-network-settings.png)

3. Install Ubuntu Server with the defaults. Create a user and, if offered, install the OpenSSH server.
   ![Server version setup](../assets/screenshots/01-vm-setup/04-ubuntu-version.png)

4. Log in and update the system:
   ```
   sudo apt update && sudo apt upgrade -y
   ```
5. Find the VM's IP address:
   ```
   ip a
   ```
   ![VM IP address](../assets/screenshots/01-vm-setup/05-vm-ip-address.png)

6. Take a VirtualBox snapshot named `Snapshot 1`. If a later step breaks, you can return to this point.


## Evidence to capture

- VirtualBox settings screen for the VM (name, RAM, CPU, disk, network)
- Ubuntu login screen or `ip a` output (hide anything private)

## Alternative

A free-tier cloud VM also works. Check the provider's current free offer before relying on it.
