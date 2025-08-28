[Home](Home) | [Build](Build-Instructions) | [Install](Installation-Guide) | [Filesystems](Filesystem-Options) | [Customize](Customization-Guide) | [Troubleshooting](Troubleshooting) | [Development](Development) | [Recovery](Recovery-Tools) | [FAQ](FAQ)

---
# Recovery Tools

Comprehensive guide to the recovery and diagnostic tools included in all nix-iso profiles.

## 🛠️ Tool Categories

All ISO profiles include a complete recovery toolset organized by function:

### Core System Tools
- **File Management:** coreutils, busybox, util-linux
- **Text Processing:** gnused, gawk, gnugrep, ripgrep, ugrep
- **Editors:** neovim, vim, nano
- **System Info:** which, file, lsof

### Network & Connectivity
- **SSH/Transfer:** openssh, rsync, curl, wget
- **Network Tools:** iproute2, iputils, mtr, traceroute, nmap
- **Advanced:** socat, netcat-openbsd
- **Data Processing:** jq, yq-go

### Storage & Filesystems
- **Partitioning:** parted, gptfdisk (sgdisk), efibootmgr
- **Filesystems:** btrfs-progs, e2fsprogs, xfsprogs, bcachefs-tools
- **Windows/USB:** ntfs3g, exfatprogs, dosfstools
- **Advanced:** cryptsetup, lvm2, mdadm

### Data Recovery
- **Disk Recovery:** ddrescue, testdisk
- **Compression:** zstd, xz, bzip2, gzip, zip, unzip, pv
- **Backup:** snapper, btrbk (for Btrfs)

### Hardware Diagnostics
- **System Info:** pciutils (lspci), usbutils (lsusb), lshw
- **Storage Health:** smartmontools (smartctl), hdparm, nvme-cli
- **Debugging:** strace, gdb

## 📊 Common Recovery Tasks

### Disk Cloning & Imaging

#### Clone Failing Disk with ddrescue
```bash
# First pass - copy easy sectors
ddrescue -n /dev/sda /dev/sdb rescue.log

# Second pass - retry bad sectors
ddrescue -r 3 /dev/sda /dev/sdb rescue.log

# Create image file instead
ddrescue -n /dev/sda disk.img rescue.log
```

#### Create Disk Image with Progress
```bash
# Using pv for progress
dd if=/dev/sda | pv -s $(blockdev --getsize64 /dev/sda) | dd of=disk.img

# Compressed image
dd if=/dev/sda | pv | zstd > disk.img.zst
```

### Filesystem Recovery

#### Btrfs Recovery
```bash
# Check filesystem
btrfs check /dev/sda2

# Try to mount with recovery options
mount -o recovery,ro /dev/sda2 /mnt

# Restore from backup
btrfs restore /dev/sda2 /recovery/

# Check and repair (DANGEROUS)
btrfs check --repair /dev/sda2
```

#### ext4 Recovery
```bash
# Check filesystem
e2fsck -f /dev/sda2

# Force check even if clean
e2fsck -f -y /dev/sda2

# Recover journal
e2fsck -f -y -b 32768 /dev/sda2
```

#### Data Recovery with TestDisk
```bash
# Launch TestDisk
testdisk

# Steps:
# 1. Select disk
# 2. Select partition table type
# 3. Analyze -> Quick Search
# 4. Select partitions to recover
# 5. Write partition table
```

### Network Diagnostics

#### Network Connectivity Testing
```bash
# Basic connectivity
ping -c 4 google.com

# Trace route
traceroute google.com
mtr google.com  # Interactive

# DNS testing
nslookup google.com
dig google.com
```

#### Port Scanning
```bash
# Quick scan
nmap -F target.com

# Service detection
nmap -sV target.com

# OS detection
sudo nmap -O target.com

# Full TCP scan
nmap -p- target.com
```

#### Network Debugging
```bash
# Watch network traffic
sudo tcpdump -i eth0

# Monitor connections
ss -tulpn
netstat -tulpn

# Test specific port
nc -zv host.com 443
```

### Hardware Diagnostics

#### Disk Health Check
```bash
# SMART status
smartctl -a /dev/sda

# Quick health check
smartctl -H /dev/sda

# Start long test
smartctl -t long /dev/sda

# Check test results
smartctl -l selftest /dev/sda

# NVMe specific
nvme smart-log /dev/nvme0n1
nvme error-log /dev/nvme0n1
```

#### System Information
```bash
# Hardware overview
lshw -short

# PCI devices
lspci -v

# USB devices
lsusb -v

# CPU info
lscpu

# Memory info
dmidecode -t memory
```

#### Performance Testing
```bash
# Disk speed
hdparm -tT /dev/sda

# Detailed I/O stats
iostat -x 1

# System performance
htop
atop
```

### Partition Management

#### Creating Partitions
```bash
# GPT partitioning
parted /dev/sda
(parted) mklabel gpt
(parted) mkpart ESP fat32 1MiB 512MiB
(parted) set 1 esp on
(parted) mkpart primary 512MiB 100%

# Alternative with sgdisk
sgdisk -Z /dev/sda  # Zap all
sgdisk -n 1:0:+512M -t 1:ef00 /dev/sda  # EFI
sgdisk -n 2:0:0 -t 2:8300 /dev/sda      # Linux
```

#### Resize Partitions
```bash
# Resize ext4
e2fsck -f /dev/sda2
resize2fs /dev/sda2 50G

# Resize Btrfs
btrfs filesystem resize 50G /mount/point

# Resize partition table
parted /dev/sda resizepart 2 100%
```

### Encryption & LVM

#### LUKS Encryption
```bash
# Create encrypted partition
cryptsetup luksFormat /dev/sda2

# Open encrypted device
cryptsetup open /dev/sda2 cryptroot

# Check status
cryptsetup status cryptroot

# Backup header
cryptsetup luksHeaderBackup /dev/sda2 --header-backup-file header.bak
```

#### LVM Management
```bash
# Create physical volume
pvcreate /dev/sda2

# Create volume group
vgcreate vg0 /dev/sda2

# Create logical volume
lvcreate -L 50G -n root vg0

# Extend volume
lvextend -L +10G /dev/vg0/root
```

### Backup & Restore

#### Btrfs Snapshots
```bash
# Create snapshot
btrfs subvolume snapshot / /.snapshots/root-$(date +%Y%m%d)

# List snapshots
btrfs subvolume list /

# Restore from snapshot
btrfs subvolume snapshot /.snapshots/root-backup /root-restored

# Send/receive backup
btrfs send /.snapshots/root-backup | btrfs receive /backup/
```

#### System Backup with rsync
```bash
# Full system backup
rsync -aHAXxv --numeric-ids --progress / /backup/

# Exclude unnecessary paths
rsync -aHAXxv --numeric-ids --progress \
  --exclude=/dev \
  --exclude=/proc \
  --exclude=/sys \
  --exclude=/tmp \
  --exclude=/run \
  --exclude=/mnt \
  --exclude=/media \
  --exclude=/lost+found \
  / /backup/
```

### File Recovery

#### Recover Deleted Files
```bash
# ext4 - using extundelete
extundelete /dev/sda2 --restore-all

# Btrfs - check for snapshots
btrfs subvolume list / | grep snapshot

# Any filesystem - using testdisk
photorec /dev/sda2
```

#### Find Large Files
```bash
# Find files over 100MB
find / -type f -size +100M 2>/dev/null

# Disk usage by directory
du -h --max-depth=1 / | sort -hr

# Interactive disk usage
ncdu /
```

## 🔄 Boot Repair

### Fix UEFI Boot
```bash
# Mount system
mount /dev/sda2 /mnt
mount /dev/sda1 /mnt/boot

# Chroot
nixos-enter

# Reinstall bootloader
bootctl install

# Update boot entries
nixos-rebuild boot
```

### Fix GRUB
```bash
# For legacy systems (if using GRUB)
grub-install /dev/sda
grub-mkconfig -o /boot/grub/grub.cfg
```

## 📝 Cheat Sheet

### Quick Commands

**System Info:**
```bash
uname -a           # Kernel version
lsblk              # Block devices
df -h              # Disk usage
free -h            # Memory usage
ps aux             # Running processes
systemctl status   # Service status
```

**Network:**
```bash
ip a               # IP addresses
ip r               # Routing table
ss -tulpn          # Network connections
nmcli dev status   # NetworkManager status
```

**Disk Operations:**
```bash
fdisk -l           # List partitions
blkid              # Block device IDs
mount | column -t  # Mounted filesystems
```

**File Operations:**
```bash
tar czf backup.tgz /path    # Create archive
tar xzf backup.tgz           # Extract archive
find / -name "*.conf"        # Find files
grep -r "text" /path         # Search in files
```

## 🚨 Emergency Procedures

### System Won't Boot
1. Boot from nix-iso
2. Mount root partition: `mount /dev/sda2 /mnt`
3. Mount boot: `mount /dev/sda1 /mnt/boot`
4. Chroot: `nixos-enter`
5. Fix issue and rebuild: `nixos-rebuild boot`

### Corrupted Filesystem
1. Boot from nix-iso
2. **DO NOT MOUNT** the filesystem
3. Run filesystem check:
   - ext4: `e2fsck -f /dev/sda2`
   - Btrfs: `btrfs check /dev/sda2`
   - XFS: `xfs_repair /dev/sda2`
4. Mount read-only first: `mount -o ro /dev/sda2 /mnt`
5. Backup important data
6. Attempt repairs

### Lost Data
1. **STOP** using the disk immediately
2. Boot from nix-iso
3. Create disk image: `ddrescue /dev/sda backup.img`
4. Work on the image, not original disk
5. Use recovery tools: `testdisk`, `photorec`

## 📚 Tool Documentation

### Getting Help
Most tools have built-in help:
```bash
command --help
man command
info command
```

### Online Resources
- [ddrescue Manual](https://www.gnu.org/software/ddrescue/manual/ddrescue_manual.html)
- [TestDisk Wiki](https://www.cgsecurity.org/wiki/TestDisk)
- [Btrfs Wiki](https://btrfs.wiki.kernel.org/)
- [smartmontools](https://www.smartmontools.org/)

---

*Back to [Home](Home) | See also: [Troubleshooting](Troubleshooting)*
