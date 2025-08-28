[Home](Home) | [Build](Build-Instructions) | [Install](Installation-Guide) | [Filesystems](Filesystem-Options) | [Customize](Customization-Guide) | [Troubleshooting](Troubleshooting) | [Development](Development) | [Recovery](Recovery-Tools) | [FAQ](FAQ)

---
# Build Instructions

Step-by-step guide to building custom NixOS ISOs from this repository.

## 📋 Prerequisites

### System Requirements
- **Operating System:** Linux (NixOS recommended) or macOS
- **RAM:** 4GB minimum (8GB+ recommended)
- **Disk Space:** 20GB+ free space
- **CPU:** Multi-core recommended for faster builds

### Software Requirements
- **Nix package manager** with flakes enabled
- **Git** for cloning the repository
- **Internet connection** for downloading dependencies

## 🔧 Setup

### 1. Install Nix (if not on NixOS)

**Linux/macOS:**
```bash
# Official installer
sh <(curl -L https://nixos.org/nix/install) --daemon

# Or single-user installation
sh <(curl -L https://nixos.org/nix/install) --no-daemon
```

### 2. Enable Flakes

Add to `~/.config/nix/nix.conf` or `/etc/nix/nix.conf`:
```
experimental-features = nix-command flakes
accept-flake-config = true
```

### 3. Configure Binary Caches (IMPORTANT)

This significantly speeds up builds by using pre-built packages:

**NixOS:** Add to `/etc/nixos/configuration.nix`:
```nix
nix.settings = {
  experimental-features = [ "nix-command" "flakes" ];
  accept-flake-config = true;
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

**Other Linux/macOS:** Add to `/etc/nix/nix.conf`:
```
accept-flake-config = true
substituters = https://cache.nixos.org https://nix-community.cachix.org https://nyx.chaotic.cx/
trusted-public-keys = nix-community.cachix.org-1:mB9FSh9qf2dCimDSUo8Zy7bkq5CX+/rkCWyvRCYg3Fs= nyx.chaotic.cx-1:HfnXSw4pj95iI/n17rIDy40agHj12WfF+Gqk6SonIT8=
```

## 🏗️ Building ISOs

### Method 1: Using Build Script (Recommended)

1. **Clone the repository:**
```bash
git clone https://github.com/dwilliam62/nix-iso.git
cd nix-iso
```

2. **Run build script:**
```bash
# Build minimal ISO
./scripts/build-iso.sh minimal

# Build GNOME ISO
./scripts/build-iso.sh gnome

# Build COSMIC ISO
./scripts/build-iso.sh cosmic
```

The script accepts friendly aliases:
- `minimal`, `min`, `cli` → nixos-minimal
- `gnome`, `desktop` → nixos-gnome  
- `cosmic`, `cosmic-de` → nixos-cosmic

### Method 2: Direct Nix Build

**Minimal ISO:**
```bash
env NIXPKGS_ALLOW_BROKEN=1 nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage --impure
```

**GNOME ISO:**
```bash
env NIXPKGS_ALLOW_BROKEN=1 nix build .#nixosConfigurations.nixos-gnome.config.system.build.isoImage --impure
```

**COSMIC ISO:**
```bash
env NIXPKGS_ALLOW_BROKEN=1 nix build .#nixosConfigurations.nixos-cosmic.config.system.build.isoImage --impure
```

### Method 3: With Custom Options

**Verbose build with logs:**
```bash
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage \
  --print-build-logs \
  --impure
```

**Using specific number of cores:**
```bash
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage \
  --cores 4 \
  --max-jobs 2 \
  --impure
```

**With temporary directory on different disk:**
```bash
export TMPDIR=/path/to/larger/disk/tmp
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage --impure
```

## 📦 Build Output

### Finding the ISO
After successful build:
```bash
# ISO location (symlinked)
ls -la ./result/iso/

# Typical output:
# nixos-ddubsos-minimal-25.05.20240315-x86_64-linux.iso
```

### Copying ISO
```bash
# Copy to convenient location
cp ./result/iso/*.iso ~/Downloads/

# Or with custom name
cp ./result/iso/*.iso ~/my-custom-nixos.iso
```

### ISO Naming Convention
```
nixos-ddubsos-<profile>-<version>-<arch>.iso
```
- `profile`: minimal | gnome | cosmic
- `version`: from config.system.nixos.label (e.g., 25.05.yyyyMMdd)
- `arch`: x86_64-linux

## ⚡ Build Optimization

### Parallel Builds
```bash
# Use all available cores
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage \
  --cores 0 \
  --max-jobs auto
```

### Incremental Builds
```bash
# Keep build artifacts between builds
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage \
  --keep-outputs \
  --keep-derivations
```

### Build Time Estimates

With binary caches configured:
- **Minimal:** 10-20 minutes
- **GNOME:** 15-30 minutes  
- **COSMIC:** 20-40 minutes

Without caches (building from source):
- **Minimal:** 1-2 hours
- **GNOME:** 2-4 hours
- **COSMIC:** 3-5 hours

## 🧹 Cleanup

### Remove Build Results
```bash
# Remove symlink
rm -f ./result

# Garbage collect old builds
nix-collect-garbage -d

# Optimize store
nix store optimise
```

### Free Disk Space
```bash
# Check store size
du -sh /nix/store

# Remove old generations and garbage
sudo nix-collect-garbage -d
sudo nix store optimise

# Check again
du -sh /nix/store
```

## 🚨 Common Build Issues

### Out of Space
```
error: writing to file: No space left on device
```
**Solution:**
- Free space: `nix-collect-garbage -d`
- Use different TMPDIR: `export TMPDIR=/larger/disk`
- Increase /tmp if using tmpfs

### Broken Packages
```
error: Package 'xyz' is marked as broken
```
**Solution:**
Use `NIXPKGS_ALLOW_BROKEN=1` environment variable

### Slow Downloads
**Solution:**
Ensure binary caches are configured (see Setup section)

### Build Hangs
**Solution:**
- Check system resources: `htop`
- Reduce parallel jobs: `--max-jobs 1`
- Check network connectivity

## 🔄 Updating the Flake

### Update All Inputs
```bash
# Update flake.lock
nix flake update

# Rebuild with updates
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage
```

### Update Specific Input
```bash
# Update only nixpkgs
nix flake update nixpkgs

# Update only chaotic
nix flake update chaotic
```

### Check for Updates
```bash
# Show current inputs
nix flake info

# Show what would be updated
nix flake update --dry-run
```

## 🧪 Testing Builds

### Quick Validation
```bash
# Check configuration without building
nix eval .#nixosConfigurations.nixos-minimal.config.system.build.isoImage.drvPath

# Check for errors
nix flake check
```

### Build VM Instead of ISO
```bash
# Faster for testing changes
nix build .#nixosConfigurations.nixos-minimal.config.system.build.vm
./result/bin/run-nixos-vm
```

### Minimal Test Build
Create a test configuration with fewer packages for faster iteration.

## 📊 Build Statistics

### Show Build Progress
```bash
# Detailed progress
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage \
  --print-build-logs \
  --verbose
```

### Analyze Build Time
```bash
# Time the build
time nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage

# Show statistics
NIX_SHOW_STATS=1 nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage
```

## 🎯 Advanced Building

### Cross-Compilation
```nix
# In flake.nix, for different architecture
nixosConfigurations.nixos-minimal-aarch64 = nixpkgs.lib.nixosSystem {
  system = "aarch64-linux";
  modules = [ ./minimal/default.nix ];
};
```

### Custom ISO Name
In your profile configuration:
```nix
isoImage.isoName = "my-custom-nixos-${config.system.nixos.label}.iso";
```

### Signed Builds
```bash
# Sign the ISO
nix sign-paths --key-file ~/.config/nix/signing-key.sec ./result
```

## 📚 Next Steps

- [Installation Guide](Installation-Guide) - Install NixOS from your ISO
- [Customization Guide](Customization-Guide) - Modify before building
- [Troubleshooting](Troubleshooting) - Fix build issues

---

*Back to [Home](Home) | Having issues? Check [Troubleshooting](Troubleshooting)*
