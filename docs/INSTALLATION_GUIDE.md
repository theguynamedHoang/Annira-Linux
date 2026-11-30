# Installation Guide

## 1. Requirements

- CPU: 64-bit, AMD64
- RAM: At least 2 GB
- Disk: At least 15 GB of free space
- USB: 8GB or Larger
- A good internet connection

## 2. Download ISO file and check

Download `annira-linux-offv1.0-nogiru-xenus-amd64.iso` from [GitHub Releases](https://github.com/theguynamedHoang/Annira-Linux/releases), and download [`SHA256SUMS`](../SHA256SUMS) from this repository. Put both files in the same directory.

Verify the ISO on Linux:

```bash
sha256sum -c SHA256SUMS
```

The result should be `OK`. If it reports `FAILED`, download the ISO again.

On Windows (PowerShell):

```powershell
Get-FileHash .\annira-linux-offv1.0-nogiru-xenus-amd64.iso -Algorithm SHA256
```

Compare the `Hash` value with the digest before the filename in `SHA256SUMS`.

## 3. Preparing a USB

### Easiest method: use a graphical tool
- **Every platform:** [Balena Etcher](https://etcher.balena.io) or [Ventoy](https://www.ventoy.net)
- **Windows:** [Rufus](https://rufus.ie) (use **DD Image** mode if asked)
- **Fedora:** Fedora Media Writer
- **Linux:** Use the `dd` command to write the image

Make sure you selected the correct drive. All data on it will be erased.

### For 'dd image' method

Identify USB Drive (Ex: /dev/sdc)

```bash
lsblk
```

Write ISO File (Change '/dev/sdc' to your actual USB Drive)

```bash
sudo dd if=annira-linux.iso of=/dev/sdc bs=4M status=progress conv=fsync
sync
```
## 4. Boot from USB

1. Plug in the USB drive and restart your computer.
2. Open the firmware boot menu during startup.
3. Select the USB drive containing the ISO.

**Secure Boot:** Annira Linux does not currently support Secure Boot.

## 5. Boot menu

When entering the boot menu, choose:

- **Start Annira Linux Live**: Booting into Annira Linux Live

or

- **Start Annira Linux Live (Nomodeset)**: Booting with basic graphic

Live login: user 'root', no password.

## 6. Manual installation

These steps copy the running live system to the target disk. Double-check the disk and partition names before formatting; formatting erases their contents.

### 6.1. Prepare the live system

#### Set the console keyboard layout and font

Default console keymap is US (en_US.UTF-8). Available layout can be listed with:

```bash
localectl list-keymaps
```

to set the keyboard layout, pass its name to loadkeys. For example, to set a Germany keyboard layout:

```bash
loadkeys de-latin1
```

Console fonts are located in /usr/share/kbd/consolefonts/ and can likewise be set with setfont(8) omitting the path and file extension. For example, to use one of the largest fonts suitable for HiDPI screens, run:

```bash
setfont ter-132b
```

#### Verify boot mode

To verify boot mode, do:

```bash
cat /sys/firmware/efi/fw_platform_size
```

- If the command returns '64' - the system is booted in UEFI mode and has a 64-bit x64 UEFI
- If the command returns '32' - the system is booted in UEFI mode and has a 32-bit UEFI.
- If it returns 'No such file or directory' - the system might be booted in BIOS or Legacy mode.

#### Connect to the Internet

To set up a network connection in the live system, follow these steps:

1. Check that your network interface is listed:

```bash
ip link
```

2. Connect to the internet with `nmtui`:

```bash
nmtui
```

Choose **Activate a connection**, select your Wi-Fi network, and enter its password. Quit `nmtui` and check the connection:

```bash
ping -c 3 google.com
```

### 6.2. Partition the disk

When recognized by the live system, disks are assigned to a block device such as /dev/sda, /dev/nvme0n1 or /dev/mmcblk0. To identify these devices, you can use

```bash
lsblk
```
or
```bash
fdisk -l
```

Results ending in rom, loop or airootfs may be ignored. mmcblk* devices ending in rpmb, boot0 and boot1 can be ignored. 

If the disk won't show up, make sure the disk controller is not RAID mode

Use a partition tool like `cfdisk` to modify the partition table. Replace `/dev/sda` with the correct disk after checking `lsblk`:

```bash
cfdisk /dev/sda
```

Example layout (/dev/sda)

UEFI (mount the EFI system partition at `/boot/efi`):
```bash
Mount point     Partition               Partition type          Suggested size

/boot/efi       /dev/efi_partition     EFI system partition   512 MiB–1 GiB
[SWAP] 	        /dev/swap_partition 	Linux swap 	        At least 4 GiB
/               /dev/root_partition 	Linux x86-64 root (/) 	Remainder of the device. At least 15–32 GiB. 
```

BIOS with an MBR partition table:
```bash
Mount point     Partition               Partition type          Suggested size

[SWAP]          /dev/swap_partition     Linux swap              At least 4 GiB
/               /dev/root_partition     Linux x86-64 root (/)   Remainder of the device. At least 15–32 GiB.
```

For BIOS booting from a GPT disk, also create an unformatted 1 MiB BIOS boot partition. Do not mount it.

### 6.3. Format and mount the partitions

Once the partitions have been created, each newly created partition must be formatted with an appropriate file system. 

With Ext4 file system on '/dev/root_partition',do:

```bash
mkfs.ext4 /dev/root_partition
```

If you created a partition for swap, do:

```bash
mkswap /dev/swap_partition
```

For the EFI partition on a UEFI install, do:

```bash
mkfs.fat -F 32 /dev/efi_partition
```

Format the EFI partition only when using UEFI. For BIOS, do not create or format an EFI partition.

### 6.4. Copy the live system

The live system root is `/`. `findmnt` can show its source and filesystem type:

```bash
findmnt /
```

Create the mount point and mount the root partition:

```bash
mkdir -p /mnt
mount /dev/root_partition /mnt
```

After that, with rsync do:

```bash
rsync -aAXHv / /mnt/ \
  --exclude='/dev/*' \
  --exclude='/proc/*' \
  --exclude='/sys/*' \
  --exclude='/run/*' \
  --exclude='/tmp/*' \
  --exclude='/mnt/*' \
  --exclude='/media/*' \
  --exclude='/lost+found' \
  --exclude='/home/*' \
  --exclude='/root/*' \
  --exclude='/var/cache/*' \
  --exclude='/var/log/*' \
  --exclude='/var/tmp/*'
```

After copying, mount the EFI partition at `/boot/efi` inside the new system. Skip this for a BIOS install:

(For UEFI System)
```bash
mkdir -p /mnt/boot/efi
mount /dev/efi_partition /mnt/boot/efi
```

If you created a swap partition, enable it with:

```bash
swapon /dev/swap_partition
```

### 6.5. Configure `/etc/fstab`

The current Annira live image includes `genfstab`. Run it from the live system, before entering the chroot, to write UUID-based entries for the mounted partitions:

```bash
genfstab -U /mnt > /mnt/etc/fstab
```

If `genfstab` is unavailable, get the partition UUIDs with `blkid` and edit `/mnt/etc/fstab` manually. Remove any live-system entries copied from the ISO and add entries for the installed partitions. Replace the example UUID values with the actual values from `blkid`; omit lines for partitions you did not create.

```fstab
UUID=<root-partition-UUID> / ext4 defaults 0 1
UUID=<efi-partition-UUID> /boot/efi vfat umask=0077 0 2
UUID=<swap-partition-UUID> none swap sw 0 0
```

Use the filesystem type you formatted the root partition with. For a BIOS installation, omit the EFI line.

### 6.6. Enter the installed system

Bind the live system's device and process filesystems, then use Debian's `chroot` command:

```bash
for dir in dev proc sys run; do
  mount --rbind "/$dir" "/mnt/$dir"
  mount --make-rslave "/mnt/$dir"
done
chroot /mnt /bin/bash
```

### 6.7. Set the time zone

For the correction time, set your localtime by doing:

```bash
ln -sf /usr/share/zoneinfo/AREA/LOCATION /etc/localtime
```

After that, run hwclock to generate /etc/adjtime:

```bash
hwclock --systohc
```

### 6.8. Set localization

Edit `/etc/locale.gen` and uncomment the UTF-8 locale you want to use. Generate it with:

```bash
locale-gen
```

Set the `LANG` variable for the installed system:

```bash
update-locale LANG=en_US.UTF-8
```

To make the console keyboard layout persistent, run:

```bash
dpkg-reconfigure keyboard-configuration
```

### 6.9. Set the hostname

Set a hostname for the installed system:

```bash
echo 'yourhostname' > /etc/hostname
```

Also update `/etc/hosts` so the local hostname matches:

```bash
nano /etc/hosts
```

Change the name after `127.0.1.1` from `annira` to `yourhostname`.

### 6.10. Rebuild the initramfs

The files copied by rsync include the initramfs of the live system, which is built to find the ISO. It will not work on your hard drive, so it must be rebuilt for the installed system.

Inside the chroot, run:

```bash
update-initramfs -u -k all
```

If the command reports that an initramfs does not exist, use `-c` instead of `-u`:

```bash
update-initramfs -c -k all
```

Check the result:

```bash
ls /boot
```

You should see matching `vmlinuz-*` and `initrd.img-*` files.

### 6.11. Set passwords and create a user

To set a password for root user, do:

```bash
passwd root
```

And entering the password

Create a regular user with `ancmd`:

```bash
ancmd --adduser yourusername
```

And to set a password, do:

```bash
passwd yourusername
```

### 6.12. Install the bootloader

These commands assume GRUB is installed in the target system. If `grub-install` is missing, install the matching Debian GRUB package inside the chroot first.

```bash
# UEFI
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=Annira
update-grub

# BIOS (replace /dev/sda with the whole target disk, not a partition)
grub-install --target=i386-pc /dev/sda
update-grub
```

### 6.13. Reboot

Exit the chroot:

```bash
exit
```

If you enabled swap, turn it off, then unmount the target partitions and reboot:

```bash
swapoff /dev/swap_partition  # omit if you did not create swap
umount -R /mnt
reboot
```
