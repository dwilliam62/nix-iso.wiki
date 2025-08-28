[Home](Home) | [Build](Build-Instructions) | [Install](Installation-Guide) | [Filesystems](Filesystem-Options) | [Customize](Customization-Guide) | [Troubleshooting](Troubleshooting) | [Development](Development) | [Recovery](Recovery-Tools) | [FAQ](FAQ)

---
# Troubleshooting

Common issues and solutions when building, using, or installing from nix-iso.

## 🔨 Build Issues

### Error: "attribute 'nixos-minimal' missing"
**Symptom:**
```
error: attribute 'nixos-minimal' in selection path 'nixosConfigurations.nixos-minimal' not found
```

**Solution:**
Use the correct attribute path:
```bash
# Correct:
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage

# Or use the build script:
./scripts/build-iso.sh minimal
```

### Build Fails with Broken Packages
**Symptom:**
```
error: Package 'xyz' is marked as broken
```

**Solutions:**
1. Use the NIXPKGS_ALLOW_BROKEN flag:
```bash
env NIXPKGS_ALLOW_BROKEN=1 nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage --impure
```

2. Or remove the broken package from configuration

### Out of Disk Space During Build
**Symptom:**
```
error: writing to file: No space left on device
```

**Solutions:**
1. Clean Nix store:
```bash
nix-collect-garbage -d
nix store optimise
```

2. Increase /tmp size:
```bash
sudo mount -o remount,size=20G /tmp
```

3. Use different build directory:
```bash
export TMPDIR=/path/to/larger/disk
nix build ...
```

### Binary Cache Not Working
**Symptom:**
Builds take hours, compiling from source

**Solution:**
Configure binary caches properly:
```bash
# Check current substituters
nix show-config | grep substituters

# Add to ~/.config/nix/nix.conf or /etc/nix/nix.conf:
experimental-features = nix-command flakes
accept-flake-config = true
substituters = https://cache.nixos.org https://nix-community.cachix.org https://nyx.chaotic.cx/
trusted-public-keys = nix-community.cachix.org-1:mB9FSh9qf2dCimDSUo8Zy7bkq5CX+/rkCWyvRCYg3Fs= nyx.chaotic.cx-1:HfnXSw4pj95iI/n17rIDy40agHj12WfF+Gqk6SonIT8=
```

## 💿 ISO Boot Issues

### ISO Won't Boot - Black Screen
**Causes & Solutions:**

1. **Secure Boot enabled:**
   - Enter UEFI/BIOS
   - Disable Secure Boot
   - Save and restart

2. **Wrong boot mode:**
   - Ensure UEFI mode (not Legacy/CSM)
   - Check boot menu for UEFI entries

3. **Graphics issues:**
   - At boot menu, press 'e'
   - Add `nomodeset` to kernel parameters
   - Press F10 to boot

### ISO Boots but Hangs
**Symptom:**
System freezes during boot process

**Solutions:**
1. Boot with debug parameters:
```
systemd.log_level=debug systemd.log_target=console
```

2. Disable problematic hardware:
```
modprobe.blacklist=nvidia,nouveau
```

3. Try safe graphics:
```
nomodeset i915.modeset=0 nouveau.modeset=0
```

### Can't Find ISO After Build
**Location:**
```bash
# ISO is in result symlink:
ls -la ./result/iso/

# Copy to convenient location:
cp ./result/iso/*.iso ~/nixos-custom.iso
```

## 🖥️ Installation Issues

### Installer Script Fails

#### "Command not found"
**Solution:**
```bash
# Ensure you're in the repo directory
cd /path/to/cloned/nix-iso
sudo ./scripts/install-btrfs.sh
```

#### "Permission denied"
**Solution:**
```bash
# Make scripts executable
chmod +x scripts/*.sh
# Run with sudo
sudo scripts/install-btrfs.sh
```

#### "No such file or directory"
**Cause:** Scripts use wrong partition names

**Solution:**
Check your disk names:
```bash
lsblk
# Edit script if needed, replacing /dev/sda with your disk
```

### Disk Partitioning Errors

#### "Device or resource busy"
**Solution:**
```bash
# Unmount all partitions
umount /mnt/boot /mnt/home /mnt/nix /mnt 2>/dev/null
# Check what's using the disk
lsof | grep /dev/sda
# Stop any processes using the disk
```

#### "GPT header invalid"
**Solution:**
```bash
# Wipe disk completely
wipefs -af /dev/sda
dd if=/dev/zero of=/dev/sda bs=1M count=100
```

### Network Issues During Install

#### Can't Download Packages
**Check connectivity:**
```bash
ping cache.nixos.org
# If fails, check network
ip addr
```

**WiFi setup:**
```bash
# Start wpa_supplicant
systemctl start wpa_supplicant

# Configure with wpa_cli
wpa_cli
> add_network
> set_network 0 ssid "NetworkName"
> set_network 0 psk "Password"
> enable_network 0
> quit
```

**Use NetworkManager instead:**
```bash
systemctl start NetworkManager
nmcli device wifi connect "SSID" password "password"
```

### nixos-install Failures

#### "No bootloader installed"
**Solution:**
Ensure ESP is mounted:
```bash
mount | grep boot
# Should show: /dev/sda1 on /mnt/boot type vfat

# If not mounted:
mount /dev/sda1 /mnt/boot
```

#### "Unable to download channel"
**Solution:**
```bash
# Update channels manually
nix-channel --update
# Or specify different channel
nixos-install --channel https://nixos.org/channels/nixos-unstable
```

## 🗂️ Filesystem-Specific Issues

### Btrfs Issues

#### "No space left" despite free space
**Cause:** Metadata full

**Solution:**
```bash
# Balance metadata
btrfs balance start -dusage=5 /
btrfs balance start -musage=5 /
```

#### Slow performance
**Solution:**
```bash
# Defragment (careful with snapshots)
btrfs filesystem defragment -r /
# Disable CoW for databases
chattr +C /var/lib/mysql
```

### ZFS Issues

#### "Cannot import pool"
**Solution:**
```bash
# Force import
zpool import -f poolname
# Import with different root
zpool import -R /mnt poolname
```

#### Missing hostId
**Error:** Pool cannot be imported at boot

**Solution:**
Generate and set hostId:
```bash
# Generate hostId
head -c 8 /dev/urandom | od -A none -t x8 | tr -d ' '
# Add to configuration.nix
networking.hostId = "12345678";
```

### bcachefs Issues

#### "Unknown filesystem type"
**Solution:**
Ensure kernel support:
```bash
# Check module
modprobe bcachefs
# Verify kernel version (needs 6.7+)
uname -r
```

## 🚨 Boot Problems After Installation

### System Won't Boot

#### "No bootable device"
**Check:**
1. UEFI boot order
2. ESP partition has files:
```bash
# From live USB, mount and check
mount /dev/sda1 /mnt
ls /mnt/EFI/
```

#### Drops to Emergency Shell
**Common causes:**
1. Wrong filesystem UUID in hardware-configuration.nix
2. Missing kernel modules

**Fix from live USB:**
```bash
# Mount your system
mount /dev/sda2 /mnt
mount /dev/sda1 /mnt/boot

# Chroot
nixos-enter

# Regenerate config
nixos-generate-config

# Rebuild
nixos-rebuild boot
```

### Graphics Issues

#### Black screen after boot
**Add to configuration.nix:**
```nix
# For NVIDIA
services.xserver.videoDrivers = [ "nvidia" ];
hardware.nvidia.modesetting.enable = true;

# Or disable acceleration
services.xserver.videoDrivers = [ "fbdev" ];
```

#### Wrong resolution
```nix
services.xserver.xrandrHeads = [{
  output = "HDMI-1";
  mode = "1920x1080";
}];
```

## 🔄 Recovery Procedures

### Boot from Live USB to Fix System

1. **Boot live USB**

2. **Mount existing system:**
```bash
# Btrfs
mount -o subvol=@ /dev/sda2 /mnt
mount -o subvol=@home /dev/sda2 /mnt/home
mount -o subvol=@nix /dev/sda2 /mnt/nix
mount /dev/sda1 /mnt/boot

# Others
mount /dev/sda2 /mnt
mount /dev/sda1 /mnt/boot
```

3. **Enter chroot:**
```bash
nixos-enter
```

4. **Fix and rebuild:**
```bash
# Edit configuration
nano /etc/nixos/configuration.nix

# Rebuild
nixos-rebuild boot
```

### Rollback to Previous Generation

#### At boot menu:
- Select older generation from systemd-boot menu

#### From running system:
```bash
# List generations
nixos-rebuild list-generations

# Switch to specific generation
nixos-rebuild switch --rollback
# Or
nixos-rebuild switch --generation 42
```

### Reset Configuration

```bash
# Backup current config
cp -r /etc/nixos /etc/nixos.backup

# Generate fresh config
nixos-generate-config --force

# Rebuild
nixos-rebuild switch
```

## 🐛 Debugging Techniques

### Enable Debug Output
```nix
# In configuration.nix
boot.kernelParams = [ "debug" "systemd.log_level=debug" ];
```

### Check Logs
```bash
# System logs
journalctl -xe
journalctl -b  # Current boot
journalctl -b -1  # Previous boot

# Service-specific
journalctl -u NetworkManager
journalctl -u display-manager
```

### Hardware Information
```bash
# List hardware
lspci -v
lsusb -v
lshw

# Check drivers
lsmod
dmesg | grep -i error
```

## 💡 Performance Issues

### Slow Boot
```bash
# Analyze boot time
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain

# Disable unnecessary services
systemctl disable service-name
```

### High Memory Usage
```bash
# Check memory
free -h
htop

# Clear caches
echo 3 > /proc/sys/vm/drop_caches
```

### Slow Package Operations
```bash
# Optimize Nix store
nix store optimise

# Use more cores
nix.settings.max-jobs = 8;
nix.settings.cores = 4;
```

## 📞 Getting Help

### Before Asking for Help

1. **Search existing issues:**
   - [GitHub Issues](https://github.com/dwilliam62/nix-iso/issues)

2. **Collect information:**
```bash
# System info
nixos-version
uname -a
lspci | grep VGA

# Error logs
journalctl -p err -b
dmesg | grep -i error
```

3. **Try minimal configuration:**
   - Remove custom packages
   - Use default kernel
   - Disable extra services

### Where to Get Help

- **GitHub Issues:** [Report bugs](https://github.com/dwilliam62/nix-iso/issues/new)
- **NixOS Discourse:** [discourse.nixos.org](https://discourse.nixos.org/)
- **NixOS Matrix:** [#nixos:nixos.org](https://matrix.to/#/#nixos:nixos.org)
- **Reddit:** [r/NixOS](https://reddit.com/r/NixOS)

### Reporting Issues

Include:
1. ISO version/commit
2. Hardware specs
3. Complete error messages
4. Steps to reproduce
5. What you've already tried

---

*Back to [Home](Home) | Next: [Development](Development)*
