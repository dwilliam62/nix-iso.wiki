**[Home](Home)** | [Build](Build-Instructions) | [Install](Installation-Guide) | [Filesystems](Filesystem-Options) | [Customize](Customization-Guide) | [Troubleshooting](Troubleshooting) | [Development](Development) | [Recovery](Recovery-Tools) | [FAQ](FAQ)

---

# NixOS ISO Builder - Custom Installation Media

Welcome to the **nix-iso** wiki! This project provides custom NixOS ISO images with cutting-edge kernel support, multiple filesystem options, and comprehensive recovery tools.


<p align="center">
  <img src="img/nixos-install-cosmic-gui-1.png" width="50%">
</p>
<p align="center">
  <img src="img/nixos-install-cosmic-gui-2.png" width="50%">
</p>
<p align="center">
  <img src="img/nixos-install-cosmic-gui-3.png" width="50%">
</p>

## 🚀 Quick Links

- [Installation Guide](Installation-Guide) - Step-by-step installation instructions
- [Filesystem Options](Filesystem-Options) - Supported filesystems and their configurations
- [Build Instructions](Build-Instructions) - How to build custom ISOs
- [Customization Guide](Customization-Guide) - Modify ISOs for your needs
- [Recovery Tools](Recovery-Tools) - Available system recovery utilities
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Development](Development) - Contributing and development workflow

## 📋 Project Overview

### Available ISO Profiles

1. **Minimal** - Lightweight CLI-only installation media
2. **GNOME** - Full GNOME desktop environment (depreciated) 
3. **COSMIC** - System76's COSMIC desktop (Recommended)

All profiles include:
- Latest Zen kernel (6.16.*) with CachyOS optimizations
- Full filesystem support (Btrfs, bcachefs, ZFS, ext4, XFS)
- Comprehensive recovery toolset
- Interactive installers for each filesystem

### Key Features

✅ **Modern Filesystems**
- Btrfs with subvolumes and zstd compression
- bcachefs with native compression
- ZFS with safe defaults and datasets
- Traditional ext4/XFS support

✅ **Interactive Installers**
- Single-disk UEFI installation scripts
- Automatic partitioning (1GB ESP + root filesystem)
- User creation with password hashing
- systemd-boot configuration

✅ **Recovery Tools**
- Data recovery (ddrescue, testdisk)
- Filesystem utilities (btrfs-progs, zfs, bcachefs-tools)
- Network diagnostics (nmap, traceroute, mtr)
- Hardware inspection (smartmontools, nvme-cli)
- Snapshot management (snapper, btrbk)

## 🔧 System Requirements

- **UEFI boot** (Legacy BIOS not supported by installers)
- **x86_64 architecture**
- **4GB RAM minimum** (8GB recommended for graphical profiles)
- **80GB disk space** for installation

## 📚 Documentation Structure

### For Users
- [Installation Guide](Installation-Guide) - Installing NixOS using these ISOs
- [Filesystem Options](Filesystem-Options) - Choosing the right filesystem
- [Recovery Tools](Recovery-Tools) - Using included recovery utilities

### For Builders
- [Build Instructions](Build-Instructions) - Building ISOs from source
- [Customization Guide](Customization-Guide) - Adding packages and features
- [Development](Development) - Contributing to the project

### Reference
- [Included Tools](Included-Tools) - Complete list of bundled software
- [Filesystem Defaults](Filesystem-Defaults) - Default mkfs and mount options
- [Troubleshooting](Troubleshooting) - Known issues and workarounds
- [FAQ](FAQ) - Frequently asked questions

## 🏃 Getting Started

### Download Pre-built ISOs
Check the [Releases](https://github.com/dwilliam62/nix-iso/releases) page for pre-built images.

### Build Your Own
```bash
git clone https://github.com/dwilliam62/nix-iso.git --depth=1 -b ddubsos-iso  ~/nix-iso 
cd nix-iso
./scripts/build-iso.sh minimal  # or gnome, cosmic
```

### Install NixOS
1. Boot from ISO
2. Run installer script:
```bash
sudo scripts/install-btrfs.sh  # or install-ext4.sh, install-zfs.sh, etc.
```

## 📦 Project Structure

```
nix-iso/
├── flake.nix          # Flake configuration
├── common.nix         # Shared configuration
├── minimal/           # Minimal profile
├── gnome/             # GNOME profile  
├── cosmic/            # COSMIC profile
├── recovery/          # Recovery tools module
├── scripts/           # Installation scripts
│   ├── install-btrfs.sh
│   ├── install-ext4.sh
│   ├── install-xfs.sh
│   ├── install-bcachefs.sh
│   └── install-zfs.sh
└── docs/              # Documentation
```

## 🤝 Contributing

See the [Development](Development) page for contribution guidelines.

## 📜 License

Apache 2.0 - See [LICENSE](https://github.com/dwilliam62/nix-iso/blob/main/LICENSE)

## 🙏 Acknowledgments

- Drew @JustAGuyLinux for creating this wiki 
- NixOS community for the excellent package manager
- JohnRTitor of the nix-iso project  [LINK](https://github.com/JohnRTitor/nix-iso)
- Chaotic-Nyx for kernel packages
- CachyOS for optimized kernels
- All contributors and testers

---

*Created by dwilliam62 | [GitHub](https://github.com/dwilliam62/nix-iso) | [Issues](https://github.com/dwilliam62/nix-iso/issues)*