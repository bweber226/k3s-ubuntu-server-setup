# K3S Ubuntu Server Setup

This repository stores the baseline setup steps for preparing Ubuntu Server 26 nodes for a K3S cluster.

## Hardware Profile

- Device: Dell OptiPlex Micro
- CPU: Intel i5
- RAM: 8 GB
- Storage: 256 GB

## Install Media

- OS: Ubuntu Server 26
- Boot media created with Rufus (USB)

## Network Plan

- VNET: `192.168.0.0/24`
- Home router DHCP range: `192.168.0.2-192.168.0.199`
- K3S server nodes: `192.168.0.20X`
- K3S agent nodes: `192.168.0.21X`

The K3S node ranges above are intentionally outside the DHCP pool.

Examples:

- Server node IPs: `192.168.0.200`, `192.168.0.201`, `192.168.0.202`
- Agent node IPs: `192.168.0.210`, `192.168.0.211`, `192.168.0.212`

## Disk Partitioning (Custom Layout)

During Ubuntu Server installation, use **Custom** storage configuration.

### K3S Server Nodes

Server nodes do not run Longhorn. Use the full disk for the OS and skip LVM logical volume setup for Longhorn.

### K3S Agent Nodes

For agent nodes, set up disk/LVM as follows.

1. Format the drive.

2. Create `/boot` partition:
    - Size: 1 GB
    - Filesystem: ext4
    - Mount point: `/boot`

    This should also create a `/boot/efi` partition (FAT32).

3. Create another partition with the rest of the disk space:

    - Leave unformatted

4. Create an LVM Volume Group:

    - Name: `vg0`
    - Backing device: the unformatted partition created in step 3

5. Create logical volume for root filesystem:

    - LV name: `lv-root`
    - Size: 50 GB
    - Filesystem: ext4
    - Mount point: `/`

6. Create logical volume for Longhorn data:

    - LV name: `lv-longhorn`
    - Size: 150 GB
    - Filesystem: ext4
    - Mount point: `/var/lib/longhorn`

7. Leave the remaining free space in `vg0` unallocated for future growth.

## Naming

- Server hostname format: `k3s-server-0X`
- Agent hostname format: `k3s-agent-0X`

## Access

- Administrative username: `ladmin`
- After setting hostname and username in the install wizard, select `Install OpenSSH server`

Credential handling:

- Store passwords/passphrases in Bitwarden.
- Do not store secrets in this repository.

If you do not already have an SSH key on your Windows machine, generate one first:

```powershell
ssh-keygen -t ed25519
```

Windows does not typically include `ssh-copy-id` with the built-in OpenSSH client, so use the PowerShell command below instead.

Windows PowerShell SSH key copy:

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh ladmin@192.168.0.201 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Use the target node hostname or IP address as needed.

After SSH keys are in place, enable passwordless sudo for `ladmin`. This is needed for Ansible so privilege escalation can run without interactive password prompts:

```bash
echo 'ladmin ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/ladmin
sudo chmod 440 /etc/sudoers.d/ladmin
sudo visudo -cf /etc/sudoers.d/ladmin
```

## Pre-Playbook Checks

These checks have been completed before starting the `k3s-ansible` playbooks.

- Static IPs are set correctly on each node.
- Hostnames are set correctly on each node.
- SSH key-based login works for `ladmin`.
- Passwordless sudo works for `ladmin`.
- Time synchronization is working and NTP is active.
- Nodes have the required network connectivity for package installation and cluster setup.
- Physical device labels have been applied with hostname and IP address.

## Notes

- Server nodes use full-disk OS layout (no Longhorn LVs).
- Agent nodes use the LVM layout above for Longhorn.
- The dedicated `/var/lib/longhorn` volume makes storage management cleaner for Longhorn.
- Label all physical devices with both hostname and IP address.
