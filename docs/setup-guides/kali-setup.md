# Kali Linux Setup Guide

This guide builds the Kali attacker VM by installing Kali from the **installer ISO** (a manual install), the same way the pfSense and Windows targets in this lab are built. Kali also offers a pre-built VM image you can import instead, but this lab uses the ISO install so every VM is built the same way and you control the user account and disk layout yourself.

## Prerequisites
- Kali Linux **Installer ISO** (download the "Installer" image from https://www.kali.org/get-kali/)
- 4 GB RAM allocated to VM
- 2 CPU cores
- 25 GB disk space (dynamic)
- VirtualBox 6.1+

## Step 1: Create the VM

1. Open VirtualBox and click **New**.
2. Set the basic options:
   - **Name**: `Kali-Attacker`
   - **Type**: `Linux`
   - **Version**: `Debian (64-bit)` (Kali is Debian-based)
3. Click **Next**.
4. Set **Memory size** to `4096` MB (4 GB), then click **Next**.
5. Select **Create a virtual hard disk now** and click **Create**.
6. Hard disk file type: leave **VDI (VirtualBox Disk Image)** selected, click **Next**.
7. Storage on physical disk: select **Dynamically allocated**, click **Next**.
8. Set the disk size to `25` GB, then click **Create**.
9. With the new VM selected, click **Settings → System → Processor** and set **Processor(s)** to `2` CPUs. Click **OK**.

## Step 2: Attach Network Adapter (Important)

This step puts the Kali VM on the untrusted DMZ segment. Do this while the VM is powered off, before you start it.

1. In VirtualBox, select the **Kali-Attacker** VM.
2. Click **Settings** → **Network**.
3. On the **Adapter 1** tab, make sure **Enable Network Adapter** is checked.
4. In the **Attached to** dropdown, select **Internal Network**.
5. In the **Name** field, type exactly: `LabNet-DMZ`
   - This name must match the DMZ internal network you assigned to pfSense's Adapter 3 in the pfSense setup guide. If the names differ by even one character, Kali will not reach the firewall or the target.
6. Leave all other adapter tabs disabled.
7. Click **OK** to save.

> Build pfSense first. Kali has no gateway until pfSense is running at `192.168.20.1` on the DMZ.

## Step 3: Install Kali from the ISO

1. Select the **Kali-Attacker** VM and click **Settings → Storage**.
2. Under the storage tree, click the **Empty** optical drive (the CD icon).
3. On the right, click the small blue disc icon next to **Optical Drive** and choose **Choose a disk file**.
4. Browse to your downloaded Kali installer ISO and select it. Click **OK**.
5. Start the VM. It will boot from the ISO.
6. At the Kali boot menu, select **Graphical install** and press **Enter**.
7. Work through the installer screens:
   - **Language**: English, then **Continue**.
   - **Location**: your country (e.g. United States), then **Continue**.
   - **Keymap**: American English, then **Continue**.
   - **Hostname**: `kali-attacker`, then **Continue**.
   - **Domain name**: leave it blank, then **Continue**.
   - **Full name for the new user**: type a name (e.g. `kali`), then **Continue**.
   - **Username for your account**: type a username (e.g. `kali`), then **Continue**.
   - **Password**: choose a password and type it twice, then **Continue**. (Remember this — a manual install does not use the `kali`/`kali` default that the pre-built image ships with.)
   - **Clock / time zone**: select yours, then **Continue**.
8. At the **Partition disks** screen:
   - Select **Guided - use entire disk**, then **Continue**.
   - Select the disk shown (there is only one), then **Continue**.
   - Select **All files in one partition (recommended for new users)**, then **Continue**.
   - Select **Finish partitioning and write changes to disk**, then **Continue**.
   - Choose **Yes** to write the changes, then **Continue**.
9. Wait for the base system to install (several minutes).
10. **Software selection**: leave the defaults selected (the Xfce desktop and the default tool set), then **Continue**.
11. **Install the GRUB boot loader**: choose **Yes**, then **Continue**. Select the disk (e.g. `/dev/sda`) as the device, then **Continue**.
12. When you see **Installation complete**, click **Continue**. The VM will reboot.
13. Remove the ISO so it does not boot the installer again: as it reboots, go to **Devices → Optical Drives → Remove disk from virtual drive**. If it asks to force unmount, choose to do so.

## Step 4: Initial Kali Configuration

1. Log in with the **username and password you created during installation** (not `kali`/`kali` — that default only applies to the pre-built live image).
2. Open a terminal and update the system:

```bash
# Update the package list
sudo apt update
```

```bash
# Apply all available upgrades
sudo apt full-upgrade -y
```

```bash
# Install the tools this lab uses
sudo apt install -y python3-pip metasploit-framework nmap
```

Each command is run on its own so you can see the result of each step before moving to the next.

## Step 5: Network Configuration

Run these inside the Kali terminal to set the static DMZ address. (On some builds the interface is `eth0`; confirm the real name first with `ip link` and substitute it below if it differs.)

```bash
# Bring the interface up
sudo ip link set eth0 up
```

```bash
# Assign the static DMZ IP address
sudo ip addr add 192.168.20.10/24 dev eth0
```

```bash
# Set the default gateway (the pfSense DMZ interface)
sudo ip route add default via 192.168.20.1 dev eth0
```

```bash
# Verify connectivity, one target at a time
ping -c 4 192.168.20.1    # pfSense DMZ gateway
ping -c 4 192.168.10.10   # Windows target on the LAN
ping -c 4 8.8.8.8         # the internet, through pfSense NAT
```

> Addresses set this way with `ip addr` are temporary and reset on reboot. That is fine for a lab you snapshot, but if you want the address to persist across reboots you can configure it permanently later (for example through `/etc/network/interfaces`).

## Step 6: Take Snapshot

Capture a clean state so you can revert to it after each exercise.

1. In VirtualBox, select the **Kali-Attacker** VM.
2. Click **Machine → Take Snapshot** (or the **Snapshots** view).
3. Set the details:
   - **Name**: `Kali-Clean-Setup`
   - **Description**: Fresh Kali with updates and tools installed
4. Click **OK**.
