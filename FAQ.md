[Home](Home) | [Build](Build-Instructions) | [Install](Installation-Guide) | [Filesystems](Filesystem-Options) | [Customize](Customization-Guide) | [Troubleshooting](Troubleshooting) | [Development](Development) | [Recovery](Recovery-Tools) | [FAQ](FAQ)

---
# Frequently Asked Questions

Common questions about nix-iso and NixOS installation.

## General Questions

### What is nix-iso?
A custom NixOS ISO builder that provides:
- Latest kernel with modern filesystem support
- Interactive installers for multiple filesystems
- Comprehensive recovery tools
- Three profile options (minimal, GNOME, COSMIC)

### Why use this instead of official NixOS ISOs?
- **Latest kernel** - Includes Zen kernel 6.8+ with CachyOS optimizations
- **bcachefs support** - Official ISOs may lack support
- **Recovery tools** - Full suite of diagnostic and repair utilities
- **Interactive installers** - Simplified installation for each filesystem
- **Pre-configured** - Optimized settings out of the box

### Which profile should I choose?
- **Minimal** - Servers, embedded systems, or custom desktop builds
- **GNOME** - Full-featured desktop with familiar interface
- **COSMIC** - Cutting-edge System76 desktop (experimental)

### What filesystems are supported?
All modern filesystems:
- Btrfs (recommended for desktop)
- ZFS (recommended for servers/NAS)
- bcachefs (experimental, modern)
- ext4 (simple, stable)
- XFS (high performance)

## Build Questions

### How long does building take?
With binary caches configured:
- Minimal: 10-20 minutes
- GNOME: 15-30 minutes
- COSMIC: 20-40 minutes

Without caches: 1-5 hours depending on profile

### Why is my build so slow?
You're likely building from source. Configure binary caches:
```nix
nix.settings = {
  substituters = [
    "https://cache.nixos.org"
    "https://nix-community.cachix.org"
    "https://nyx.chaotic.cx/"
  ];
  trusted-public-keys = [
    "nix-community.cachix.org-1:mB9FSh9qf2dCimDSUo8Zy7bkq5CX+/rkCWyvRCYg3Fs="
    "nyx.chaotic.cx-1:HfnXSw4pj95iI/n17rIDy40agHj12WfF+Gqk6SonIT8="
  ];
};
```

### What does NIXPKGS_ALLOW_BROKEN=1 do?
Allows building packages marked as broken. Sometimes needed for experimental features or newer kernels.

### Can I build on macOS?
Yes, but:
- Can't test ISO directly (no KVM)
- May have some build issues
- Use Linux VM for best experience

## Installation Questions

### Do I need UEFI?
Yes, the installer scripts require UEFI. For Legacy BIOS, you'll need manual installation.

### Can I dual-boot with Windows?
Yes, but:
1. Install Windows first
2. Shrink Windows partition
3. Disable Fast Startup in Windows
4. Disable Secure Boot
5. Install NixOS to free space

### How much space do I need?
- Minimum: 20GB
- Recommended: 50GB+
- With full desktop: 100GB+

### Can I encrypt my disk?
Yes, but not with the automated installers. See manual installation with LUKS in [Installation Guide](Installation-Guide).

### What's the default username/password?
Live ISO:
- Username: `nixos`
- Password: none (passwordless)

After installation:
- Set during installation process
- Or change with `passwd` command

## Filesystem Questions

### Which filesystem should I use?

**For desktop/laptop:** Btrfs
- Snapshots for easy recovery
- Compression saves space
- Good all-around choice

**For servers/NAS:** ZFS
- Best data integrity
- Advanced features
- Enterprise-grade

**For simplicity:** ext4
- Maximum compatibility
- Very stable
- No advanced features

### Can I convert filesystems later?
- ext4 → Btrfs: Yes, with `btrfs-convert`
- Others: No, requires backup and restore

### Do I need swap?
The installers enable zswap (compressed RAM swap). For hibernation or heavy workloads, add a swap partition manually.

### Why use subvolumes/datasets?
- Separate snapshots for different data
- Different mount options per subvolume
- Easier backups and management
- Exclude certain paths from snapshots

## Troubleshooting Questions

### My system won't boot after installation
1. Check Secure Boot is disabled
2. Verify UEFI boot order
3. Boot from USB and check:
```bash
mount /dev/sda1 /mnt
ls /mnt/EFI/
```

### How do I access the system from Live USB?
```bash
# Mount root
mount /dev/sda2 /mnt
# Mount boot
mount /dev/sda1 /mnt/boot
# Chroot
nixos-enter
```

### Network isn't working
**Ethernet:** Should work automatically

**WiFi:** Use NetworkManager:
```bash
nmcli device wifi connect "SSID" password "password"
```

### How do I rollback changes?
**At boot:** Select previous generation from boot menu

**From running system:**
```bash
nixos-rebuild list-generations
nixos-rebuild switch --rollback
```

## Customization Questions

### How do I add packages to the ISO?
Edit the appropriate configuration file:
- All profiles: `common.nix`
- Specific profile: `<profile>/default.nix`

Add packages:
```nix
environment.systemPackages = with pkgs; [
  mypackage
];
```

### Can I change the kernel?
Yes, in `common.nix`:
```nix
boot.kernelPackages = pkgs.linuxPackages_latest;  # or _lts, _zen, etc.
```

### How do I create my own profile?
1. Copy existing profile directory
2. Modify configuration
3. Add to `flake.nix`
4. Build with `nix build`

See [Customization Guide](Customization-Guide) for details.

### Can I prebake my configuration into the ISO?
Yes, add your configuration to the profile. The ISO will include it, but `nixos-generate-config` will overwrite during installation unless you modify the installer scripts.

## Development Questions

### How do I contribute?
1. Fork the repository
2. Create feature branch
3. Make changes
4. Test thoroughly
5. Submit pull request

See [Development Guide](Development) for details.

### Where do I report bugs?
[GitHub Issues](https://github.com/dwilliam62/nix-iso/issues)

### Can I become a maintainer?
Yes, through consistent quality contributions and engagement with the project.

## Advanced Questions

### Can I use this for automated deployments?
Yes, modify installer scripts for automation or use NixOS deployment tools like:
- nixos-anywhere
- nixops
- colmena

### How do I sign my builds?
```bash
nix sign-paths --key-file signing-key.sec ./result
```

### Can I cross-compile for ARM?
Theoretically yes, but untested. Modify `flake.nix`:
```nix
system = "aarch64-linux";
```

### How do I minimize ISO size?
- Remove unnecessary packages
- Disable documentation
- Exclude firmware blobs
- Use minimal profile as base

### Can I include proprietary drivers?
Yes, they're enabled by default via:
```nix
nixpkgs.config.allowUnfree = true;
```

## Recovery Questions

### Can I use this as a rescue disk?
Yes! All profiles include comprehensive recovery tools. Boot the ISO and use tools like:
- `ddrescue` for disk cloning
- `testdisk` for partition recovery
- `btrfs`/`zfs` tools for filesystem repair

### How do I recover deleted files?
1. Stop using the disk immediately
2. Boot from nix-iso
3. Use `testdisk` or `photorec`
4. Work on disk image, not original

### Can I reset a forgotten password?
1. Boot from nix-iso
2. Mount and chroot into system
3. Run `passwd username`
4. Reboot

## Performance Questions

### Why is NixOS slower than other distros?
It's usually not slower, but:
- First boot takes time (building caches)
- Package operations can be slower (purity overhead)
- Benefits: reproducibility, rollbacks, declarative config

### How do I optimize performance?
```nix
# More build cores
nix.settings.max-jobs = "auto";
nix.settings.cores = 0;

# Optimize store regularly
nix.optimise.automatic = true;

# Performance kernel
boot.kernelPackages = pkgs.linuxPackages_zen;
```

### Does Nix use more disk space?
Yes, because:
- Multiple versions kept for rollbacks
- No shared libraries between versions
- Solution: Regular garbage collection

---

*Still have questions? Open an [issue](https://github.com/dwilliam62/nix-iso/issues) on GitHub!*

*Back to [Home](Home)*
