[Home](Home) | [Build](Build-Instructions) | [Install](Installation-Guide) | [Filesystems](Filesystem-Options) | [Customize](Customization-Guide) | [Troubleshooting](Troubleshooting) | [Development](Development) | [Recovery](Recovery-Tools) | [FAQ](FAQ)

---
# Development Guide

Contributing to nix-iso and development workflow guidelines.

## 🚀 Getting Started

### Prerequisites
- Nix with flakes enabled
- Git
- 20+ GB free disk space for builds
- GitHub account for contributions

### Setup Development Environment

1. **Fork and clone:**
```bash
# Fork on GitHub first, then:
git clone https://github.com/YOUR-USERNAME/nix-iso.git
cd nix-iso
git remote add upstream https://github.com/dwilliam62/nix-iso.git
```

2. **Enable flakes:**
```bash
# Add to ~/.config/nix/nix.conf or /etc/nix/nix.conf
experimental-features = nix-command flakes
accept-flake-config = true
```

3. **Configure binary caches:**
```nix
# Speeds up builds significantly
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

## 📁 Project Structure

```
nix-iso/
├── flake.nix              # Main flake configuration
├── flake.lock             # Pinned dependencies
├── common.nix             # Shared configuration
├── minimal/               # Minimal profile
│   └── default.nix       
├── gnome/                 # GNOME profile
│   └── default.nix
├── cosmic/                # COSMIC profile
│   ├── cosmic.nix        # COSMIC-specific config
│   └── default.nix
├── recovery/              # Recovery tools
│   ├── default.nix       # Module entry
│   └── recovery-tools.nix # Tool definitions
├── scripts/               # Installation scripts
│   ├── build-iso.sh      # Build helper
│   └── install-*.sh      # FS installers
└── docs/                  # Documentation
```

### Key Files

**flake.nix**
- Defines inputs (nixpkgs, chaotic, etc.)
- Configures nixosConfigurations for each profile
- Sets up binary caches

**common.nix**
- Kernel configuration (CachyOS)
- Base packages
- Filesystem support
- Shared services

**recovery-tools.nix**
- Comprehensive toolset
- Recovery utilities
- Diagnostic tools

## 🔨 Building ISOs

### Quick Build
```bash
# Use the helper script
./scripts/build-iso.sh minimal  # or gnome, cosmic

# Or direct nix build
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage
```

### Development Build (faster)
```bash
# Skip some optimizations for faster iteration
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage \
  --no-link \
  --print-build-logs
```

### Testing Changes
```bash
# Evaluate configuration without building
nix eval .#nixosConfigurations.nixos-minimal.config.system.build.isoImage.drvPath

# Check for errors
nix flake check

# Update flake inputs
nix flake update
```

## 🧪 Testing

### Local VM Testing
```bash
# Build and run in QEMU
nix build .#nixosConfigurations.nixos-minimal.config.system.build.vm
./result/bin/run-nixos-vm

# With more RAM
NIX_QEMU_OPTS="-m 4096" ./result/bin/run-nixos-vm
```

### USB Testing
```bash
# Write to USB (careful with device selection!)
sudo dd if=./result/iso/*.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

### Automated Testing
Create test configuration:
```nix
# tests/installer.nix
{ pkgs, ... }:
{
  name = "installer-test";
  
  machine = { config, pkgs, ... }: {
    imports = [ ../minimal/default.nix ];
    virtualisation.memorySize = 2048;
  };
  
  testScript = ''
    machine.wait_for_unit("multi-user.target")
    machine.succeed("which install-btrfs.sh")
    machine.succeed("parted --version")
  '';
}
```

Run test:
```bash
nix build .#checks.x86_64-linux.installer-test
```

## 🎯 Development Workflow

### Adding a New Package

1. **Add to appropriate module:**
```nix
# For all profiles - edit common.nix
environment.systemPackages = with pkgs; [
  existing-packages
  new-package  # Add here
];

# For specific profile - edit profile/default.nix
environment.systemPackages = with pkgs; [
  profile-specific
  new-package  # Or here
];
```

2. **Test the build:**
```bash
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage
```

### Adding a New Installer Script

1. **Create script in `scripts/`:**
```bash
#!/usr/bin/env bash
set -euo pipefail

# Your installer logic
echo "Installing with new filesystem..."
```

2. **Make executable:**
```bash
chmod +x scripts/install-newfs.sh
```

3. **Test in VM or live environment**

### Creating a New Profile

1. **Create profile directory:**
```bash
mkdir -p myprofile
```

2. **Create `myprofile/default.nix`:**
```nix
{ config, pkgs, lib, ... }:

{
  imports = [
    ../common.nix
    ../recovery/recovery-tools.nix
  ];
  
  # Your profile configuration
  services.xserver = {
    enable = true;
    windowManager.awesome.enable = true;
  };
  
  environment.systemPackages = with pkgs; [
    awesome
    firefox
    terminal
  ];
  
  isoImage.isoName = "nixos-myprofile.iso";
}
```

3. **Add to `flake.nix`:**
```nix
nixosConfigurations = {
  nixos-myprofile = nixpkgs.lib.nixosSystem {
    inherit system;
    specialArgs = { inherit inputs; };
    modules = [
      ./myprofile/default.nix
      # Other modules...
    ];
  };
};
```

4. **Build and test:**
```bash
nix build .#nixosConfigurations.nixos-myprofile.config.system.build.isoImage
```

## 🔧 Advanced Development

### Working with Overlays

Add custom packages via overlay:
```nix
# In flake.nix or common.nix
nixpkgs.overlays = [
  (final: prev: {
    my-custom-tool = final.callPackage ./pkgs/my-custom-tool { };
    
    # Override existing package
    neovim = prev.neovim.override {
      configure = {
        packages.myVimPackage = with prev.vimPlugins; {
          start = [ vim-nix telescope ];
        };
      };
    };
  })
];
```

### Custom Kernel Configuration

```nix
# In common.nix
boot.kernelPackages = let
  customKernel = pkgs.linuxPackages_latest.kernel.override {
    structuredExtraConfig = with lib.kernel; {
      PREEMPT_RT = yes;
      DEBUG_INFO = no;
    };
  };
in pkgs.linuxPackagesFor customKernel;
```

### Adding Binary Cache

For large custom packages:
```nix
# Setup cachix
nix-shell -p cachix --run "cachix create mycache"

# Push builds
nix build .#package
nix-store -qR --include-outputs $(nix-store -qD ./result) | cachix push mycache
```

## 📝 Code Style Guidelines

### Nix Files
- Use 2-space indentation
- Sort lists alphabetically when sensible
- Group related options
- Comment complex configurations

Example:
```nix
{ config, pkgs, lib, ... }:

{
  # Boot configuration
  boot = {
    loader.systemd-boot.enable = true;
    loader.efi.canTouchEfiVariables = true;
    
    kernelPackages = pkgs.linuxPackages_latest;
    kernelParams = [
      "quiet"
      "splash"
    ];
  };
  
  # Network configuration
  networking = {
    hostName = "nixos";
    networkmanager.enable = true;
  };
  
  # Package list (alphabetically sorted)
  environment.systemPackages = with pkgs; [
    curl
    git
    htop
    vim
    wget
  ];
}
```

### Shell Scripts
- Use `#!/usr/bin/env bash`
- Set safety flags: `set -euo pipefail`
- Quote variables: `"$VAR"`
- Use meaningful variable names

Example:
```bash
#!/usr/bin/env bash
set -euo pipefail

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly TARGET_DISK="${1:-}"

if [[ -z "$TARGET_DISK" ]]; then
    echo "Usage: $0 <disk>" >&2
    exit 1
fi

echo "Installing to disk: $TARGET_DISK"
```

## 🐛 Debugging Techniques

### Nix Debugging

```bash
# Show derivation
nix show-derivation .#nixosConfigurations.nixos-minimal.config.system.build.isoImage

# Interactive debugging
nix repl
> :l <nixpkgs>
> :b stdenv.mkDerivation { name = "test"; }

# Trace evaluation
NIX_SHOW_STATS=1 nix build ...

# Debug specific option
nixos-option boot.kernelPackages
```

### Build Debugging

```bash
# Keep build directory on failure
nix build --keep-failed .#package

# Enter build environment
nix develop
# or
nix-shell -A package

# Verbose output
nix build -L .#package
```

## 🚢 Contributing

### Before Submitting PR

1. **Test your changes:**
```bash
# Check flake
nix flake check

# Build affected profiles
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage
```

2. **Update documentation:**
- Update relevant .md files
- Add comments for complex code
- Update CHANGELOG.md

3. **Format code:**
```bash
# Format Nix files
nixpkgs-fmt *.nix
```

### Pull Request Process

1. **Create feature branch:**
```bash
git checkout -b feature/my-feature
```

2. **Make changes and commit:**
```bash
git add .
git commit -m "feat: add awesome feature

- Detailed description
- What problem it solves
- Any breaking changes"
```

3. **Push and create PR:**
```bash
git push origin feature/my-feature
# Create PR on GitHub
```

### Commit Message Format
```
type(scope): subject

body

footer
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `chore`: Maintenance
- `refactor`: Code refactoring

## 🏭 CI/CD

### GitHub Actions Workflow

The project uses GitHub Actions for CI:
```yaml
# .github/workflows/build.yml
name: Build ISO
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: cachix/install-nix-action@v22
      - uses: cachix/cachix-action@v12
        with:
          name: nix-iso
          authToken: '${{ secrets.CACHIX_AUTH_TOKEN }}'
      - run: nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage
```

### Local CI Testing
```bash
# Run same checks as CI
nix flake check
nix build .#nixosConfigurations.nixos-minimal.config.system.build.isoImage
```

## 📚 Resources

### Documentation
- [Nix Manual](https://nixos.org/manual/nix/stable/)
- [Nixpkgs Manual](https://nixos.org/manual/nixpkgs/stable/)
- [NixOS Manual](https://nixos.org/manual/nixos/stable/)
- [Nix Pills](https://nixos.org/guides/nix-pills/)

### Tools
- [nix-tree](https://github.com/utdemir/nix-tree) - Visualize dependencies
- [nixpkgs-fmt](https://github.com/nix-community/nixpkgs-fmt) - Format Nix code
- [statix](https://github.com/nerdypepper/statix) - Lint Nix code
- [deadnix](https://github.com/astro/deadnix) - Find dead code

### Community
- [NixOS Discourse](https://discourse.nixos.org/)
- [NixOS Reddit](https://reddit.com/r/NixOS)
- [NixOS Matrix](https://matrix.to/#/#nixos:nixos.org)

## 🤝 Maintainers

Current maintainers:
- [@dwilliam62](https://github.com/dwilliam62) - Project creator

### Becoming a Maintainer
- Consistent quality contributions
- Understanding of project goals
- Active in issue discussions
- Helps review PRs

---

*Back to [Home](Home) | [Report Issues](https://github.com/dwilliam62/nix-iso/issues)*
