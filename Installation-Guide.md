[Home](Home) | [Build](Build-Instructions) | [Install](Installation-Guide) | [Filesystems](Filesystem-Options) | [Customize](Customization-Guide) | [Troubleshooting](Troubleshooting) | [Development](Development) | [Recovery](Recovery-Tools) | [FAQ](FAQ)

---
# Installation Guide

This guide walks through installing NixOS using the custom ISO images and included installer scripts.

## 📋 Prerequisites

- **UEFI-capable system** (Legacy BIOS not supported by installer scripts)
- **USB drive** (4GB+ for ISO)
- **Target disk** with at least 20GB free space
- **Internet connection** (for package downloads during installation)

## 🔥 Creating Installation Media

### Download ISO
1. Download from [Releases](https://github.com/dwilliam62/nix-iso/releases) or [build your own](Build-Instructions)
2. Choose profile:
   - `nixos-minimal` - CLI only, smallest size
   - `nixos-gnome` - Full GNOME desktop
   - `nixos-cosmic` - COSMIC desktop (experimental)

### Write to USB

**Linux:**
```bash
sudo dd if=nixos-ddubsos-*.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

**macOS:**
```bash
sudo dd if=nixos-ddubsos-*.iso of=/dev/diskN bs=4m
```

**Windows:**
Use [Rufus](https://rufus.ie/) or [balenaEtcher](https://www.balena.io/etcher/)

## 🚀 Boot and Installation

### 1. Boot from USB
- Enter UEFI/BIOS (usually F2, F12, DEL during boot)
- Disable Secure Boot if enabled
- Select USB as boot device

### 2. Connect to Network

**Ethernet:** Should connect automatically

**WiFi:**
```bash
sudo systemctl start wpa_supplicant
wpa_cli
> add_network
> set_network 0 ssid "YourNetworkName"  
> set_network 0 psk "YourPassword"
> enable_network 0
> quit
```

### 3. Identify Target Disk
```bash
lsblk -o NAME,SIZE,TYPE,MODEL
```
Common disk names:
- `/dev/sda` - SATA drives
- `/dev/nvme0n1` - NVMe SSDs
- `/dev/vda` - Virtual machines

### 4. Run Interactive Installer

Choose installer based on desired filesystem:

#### Btrfs (Recommended)
Best for desktops with snapshot support and compression:
```bash
sudo scripts/install-btrfs.sh
```
Features:
- Subvolumes: @, @home, @nix, @snapshots
- zstd compression
- Async discard (TRIM)

#### ZFS
Advanced features, great for servers:
```bash
sudo scripts/install-zfs.sh
```
Features:
- Datasets with compression
- Automatic scrubbing
- Generated hostId for boot

#### bcachefs
Modern CoW filesystem with native compression:
```bash
sudo scripts/install-bcachefs.sh
```
Features:
- Built-in zstd compression
- Modern design

#### ext4
Traditional, stable filesystem:
```bash
sudo scripts/install-ext4.sh
```

#### XFS
High-performance for large files:
```bash
sudo scripts/install-xfs.sh
```

### 5. Installer Prompts

The installer will ask for:

1. **Target disk** - Confirm disk selection (e.g., /dev/sda)
2. **Timezone** - e.g., "America/New_York" or "Europe/London"
3. **Keyboard layout** - e.g., "us" or "de"
4. **Hostname** - Computer name
5. **Username** - Your login name
6. **Password** - Set user password (optional, can set later)
7. **Root password** - Set during final installation step

## 🔧 Manual Installation

For custom partitioning or advanced setups:

### 1. Partition Disk
```bash
# Create GPT table
parted /dev/sda mklabel gpt

# Create ESP partition (1GB)
parted /dev/sda mkpart ESP fat32 1MiB 1025MiB
parted /dev/sda set 1 esp on

# Create root partition (rest of disk)
parted /dev/sda mkpart primary 1025MiB 100%
```

### 2. Format Partitions

**ESP:**
```bash
mkfs.fat -F32 -n EFI /dev/sda1
```

**Root (choose one):**
```bash
# Btrfs
mkfs.btrfs -f -L nixos /dev/sda2

# ext4
mkfs.ext4 -L nixos /dev/sda2

# XFS
mkfs.xfs -f -L nixos /dev/sda2
```

### 3. Mount Filesystems

**Btrfs with subvolumes:**
```bash
mount /dev/sda2 /mnt
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@nix
umount /mnt

mount -o compress=zstd,subvol=@ /dev/sda2 /mnt
mkdir -p /mnt/{home,nix,boot}
mount -o compress=zstd,subvol=@home /dev/sda2 /mnt/home
mount -o compress=zstd,subvol=@nix /dev/sda2 /mnt/nix
mount /dev/sda1 /mnt/boot
```

**Others:**
```bash
mount /dev/sda2 /mnt
mkdir -p /mnt/boot
mount /dev/sda1 /mnt/boot
```

### 4. Generate Configuration
```bash
nixos-generate-config --root /mnt
```

### 5. Edit Configuration
```bash
nano /mnt/etc/nixos/configuration.nix
```

Add essential settings:
```nix
{
  # Boot
  boot.loader.systemd-boot.enable = true;
  boot.loader.efi.canTouchEfiVariables = true;
  
  # Networking
  networking.hostName = "your-hostname";
  networking.networkmanager.enable = true;
  
  # User
  users.users.yourname = {
    isNormalUser = true;
    extraGroups = [ "wheel" "networkmanager" ];
  };
  
  # Enable SSH
  services.openssh.enable = true;
  
  # System
  system.stateVersion = "24.11";
}
```

### 6. Install
```bash
nixos-install
```

## 📡 Post-Installation

### First Boot
1. Remove USB and reboot
2. Login with your username
3. Set passwords if not done during install:
```bash
passwd          # User password
sudo passwd     # Root password
```

### Update System
```bash
sudo nix-channel --update
sudo nixos-rebuild switch
```

### Enable Flakes (Recommended)
Edit `/etc/nixos/configuration.nix`:
```nix
nix.settings.experimental-features = [ "nix-command" "flakes" ];
```

### Install Additional Software
Edit `/etc/nixos/configuration.nix`:
```nix
environment.systemPackages = with pkgs; [
  firefox
  git
  neovim
  htop
];
```

Apply changes:
```bash
sudo nixos-rebuild switch
```

## 🔍 Verification

### Check Mounts
```bash
mount | grep -E '^/dev/'
df -h
```

### Check Boot
```bash
bootctl status
```

### Check Network
```bash
ip addr
ping google.com
```

## ⚠️ Troubleshooting

### Boot Issues
- Ensure Secure Boot is disabled
- Check ESP is mounted at `/boot`
- Verify `boot.loader.systemd-boot.enable = true` in configuration

### Network Issues
- Try `sudo systemctl restart NetworkManager`
- Check `rfkill list` for blocked wireless
- Manually configure with `nmcli` or `nmtui`

### Filesystem Issues
- **Btrfs:** Check with `btrfs filesystem show`
- **ZFS:** Ensure hostId is set in configuration
- **bcachefs:** Verify kernel support with `modprobe bcachefs`

### Installation Fails
- Check disk space: `df -h /mnt`
- Verify network: `ping cache.nixos.org`
- Review logs: `journalctl -xe`

## 📚 Next Steps

- [Customization Guide](Customization-Guide) - Personalize your installation
- [Filesystem Options](Filesystem-Options) - Learn about filesystem features
- [Recovery Tools](Recovery-Tools) - System maintenance and recovery

---

*Need help? Open an [issue](https://github.com/dwilliam62/nix-iso/issues) on GitHub*
