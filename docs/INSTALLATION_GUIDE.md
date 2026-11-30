# Installation Guide

## 1. Requirements

- CPU: 64-bit, AMD64
- RAM: At least 2GB of Ram
- Hard drive: At leasr 15GB of free space
- USB: 8GB or Larger
- A good internet connection

## 2. Download ISO file and check

Download 'annira-linux-offvX.X-nogira-xenus-amd64.iso' and 'SHA256SUMS' from [Release](https://github.com/theguynamedHoang/Annira-Linux/releases/tag/offv-release)

Check:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

Result should be 'OK' or somethings simillar. If it show 'FAILED', please redownload it.

On Windows (PowerShell):

```powershell
Get-FileHash .\annira-linux-offvX.X-nogiru-xenus-amd64.iso -Algorithm SHA256
```

Compare the result with the 'SHA256SUMS' file contents.

## 3. Preparing a USB

### Easiest method: use the currently tool with UI
- **Every platform:** [Balena Etcher](https://etcher.balena.io) or [Ventoy](https://www.ventoy.net)
- **Windows:** [Rufus](https://rufus.ie) (use **DD Image** mode if asked)
- **Fedora:** Fedora Media Writer
- **Linux:** You can use 'dd' command to write the image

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
2. Boot into UEFI entry menu right after it booted up
3. Select USB Drive that contain ISO File.

**Secure Boot:** [Annira Linux didn't support Secure Boot yet]

## 5. Boot menu

When entering the boot menu, choose:

- **Start Annira Linux Live**: Booting into Annira Linux Live

or

- **Start Annira Linux Live (Nomodeset)**: Booting with basic graphic

Live login: user 'root', no password.

## 6. Installation step

## 1. Pre-installation

### 1.1. Set the console keyboard layout and font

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

### 1.2 Verify boot mode

To verify boot mode, do:

```bash
cat /sys/firmware/efi/fw_platform_size
```

- If the command returns '64' - the system is booted in UEFI mode and has a 64-bit x64 UEFI
- If the command returns '32' - the system is booted in UEFI mode and has a 32-bit UEFI.
- If it returns 'No such file or directory' - the system might be booted in BIOS or Legacy mode.

### 1.3 Connect to the Internet

to set up a network connection in Live System, go through the following steps:

1. Ensure your network interface is listed and enable, for example with ip-link:

```bash
ip link
```

2. Connect Internet using nmtui.

Annira Linux has already integrated 'nmtui' for easier internet connection

To enable 'nmtui', do in your console:

```bash
nmtui
```

2.2. After that, locate option 'Activate a connection' 

2.3. Locating to Wifi, choose your wifi and connect it with your wifi password.

2.4. Quit 'nmtui' and test the network:

```bash
ping -c 3 google.com
```

### 1.4. Partition the disks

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

Use a partition tool like 'cfdisk' to modify partition tables. For example with /dev/sda:

```bash
cfdisk /dev/sda
```

Example layout (/dev/sda)

UEFI:
```bash
Mount point 	Partition 	        Partition type 	        Suggested size

/boot 	        /dev/efi_partition 	EFI system partition 	1 GiB
[SWAP] 	        /dev/swap_partition 	Linux swap 	        At least 4 GiB
/               /dev/root_partition 	Linux x86-64 root (/) 	Remainder of the device. At least 15–32 GiB. 
```

BIOS:
```bash
Mount point     Partition               Partition type          Suggested size

[SWAP]          /dev/swap_partition     Linux swap              At least 4 GiB
/               /dev/root_partition     Linux x86-64 root (/)   Remainder of the device. At least 15–32 GiB.
```

### 1.5. Format the partition 

Once the partitions have been created, each newly created partition must be formatted with an appropriate file system. 

With Ext4 file system on '/dev/root_partition',do:

```bash
mkfs.ext4 /dev/root_partition
```

If you created a partition for swap, do:

```bash
mkswap /dev/swap_partition
```

For EFI partition, do:

```bash
mkfs.fat -F 32 /dev/efi_partition
```

Reminder: Only for UEFI System, If you have a BIOS one, It won't be working.

### 1.6. Install

1.6.1. Rsync root system

Use:

```bash
findmnt /
```

To Identify where's the root system is. Once, you located it, mount root parttition (/dev/root_partition) to 'mnt':

Mount the EFI partition and enable swap **after** rsync, but **before** generating fstab.

```bash
mount /dev/root_partition /mnt
```

After that, with rsync do:

```bash
rsync -aAXHv /root_system_directory/ /mnt \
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

Once it done, mount EFI Partition and Swapon:

(For UEFI System)
```bash
mount /dev/efi_partition /mnt/boot
```

If you created a sawp partition, enable it with:

```bash
swapon /dev/swap_partition
```

## 2. Installation

### 2.1. Fstab

For the system to working, you will need to generate an fstab file using a tool called 'genfstab' from arch. For example:

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

Check the result '/mnt/etc/fstab' file, and editing it in case of errors

### 2.2 Chroot

To entering to the new system's enviroment, tools and configurations for the next steps as if you were booted into it, do:

```bash
arch-chroot -S /mnt /bin/bash
```

Reminder: Some tools cannot be used inside of chroot

### 2.3 Time

For the correction time, set your localtime by doing:

```bash
ln -sf /usr/sahre/zoneinfo/AREA/LOCATION/ /etc/localtime
```

After that, run hwclock to generate /etc/adjtime:

```bash
hwclock --systohc
```

### 2.4 Localization

To use the correct region and language specific formatting, edit '/etc/locale.gen and uncomment the UTF-8 locales you will using. Generate the locales by running:

```bash
locale-gen
```

Create the locale.conf file, and set the LANG variable accordingly: 

```bash
echo 'LANG=en_US.UTF-8' >> /etc/locale.conf
```

If you set the console keyboard layout, make the changes persistent in vconsole.conf:

```bash
echo 'KEYMAP=de-latin1' >> /etc/vconsole.conf
```

### 2.5 Network configuration

To assign a consistent, identifiable name to your system. Adjust hostname file by doing:

```bash
echo 'yourhostname' > /etc/hostname
```

Or you can using 'nmtui' to adjust hostname file

Changing /etc/hostname is not enough, you need to editing the /etc/hosts file to ensure the system working normally

```bash
nano /etc/hosts
```

Locate to '127.0.1.1', change 'annira' to 'yourhostname'.

### 2.6 Initramfs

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

## 3. User account and root account

### 3.1 Root password

To set a password for root user, do:

```bash
passwd root
```

And entering the password

### 3.2 User account and password

If you want a user account, you can create with 'ancmd' command:

```bash
ancmd --adduser yourusername
```

And to set a password, do:

```bash
passwd yourusername
```

## 4. Bootloader

For example with grub:

```bash
# UEFI
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=Annira
update-grub

# BIOS
grub-install --target=i386-pc /dev/sda
update-grub
```

## 5 Reboot

Exit the chroot enviroment by typing 'exit'

Manually unmount all the partitions with 'umount -R /mnt'

Finally, restart the machine by typing 'reboot', any partition still mounted will be auto umounted
