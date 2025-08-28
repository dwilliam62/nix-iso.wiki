[Home](Home) | [Build](Build-Instructions) | [Install](Installation-Guide) | [Filesystems](Filesystem-Options) | [Customize](Customization-Guide) | [Troubleshooting](Troubleshooting) | [Development](Development) | [Recovery](Recovery-Tools) | [FAQ](FAQ)

---
# Customization Guide

Learn how to customize the nix-iso project to create ISOs tailored to your specific needs.

## 🏗️ Project Architecture

Understanding the structure helps you customize effectively:

```
nix-iso/
├── flake.nix          # Main flake defining all configurations
├── common.nix         # Shared settings across all profiles
├── minimal/           # Minimal profile configuration
├── gnome/            # GNOME profile configuration  
├── cosmic/           # COSMIC profile configuration
├── recovery/         # Recovery tools module
└── scripts/          # Installation scripts
```

### Configuration Hierarchy
1. **flake.nix** - Defines nixosConfigurations, inputs, and outputs
2. **common.nix** - Base configuration imported by all profiles
3. **Profile modules** - Specific settings per profile (minimal, gnome, cosmic)
4. **recovery-tools.nix** - Comprehensive toolset included everywhere

## 📦 Adding Packages

### Global Packages (All ISOs)
Edit `common.nix`:
```nix
environment.systemPackages = with pkgs; [
  vim
  git
  curl
  # Add your packages here
  emacs
  tmux
  zsh
];
```

### Profile-Specific Packages
Edit the profile's `default.nix` (e.g., `minimal/default.nix`):
```nix
environment.systemPackages = with pkgs; [
  # Existing packages
  neovim
  htop
  # Add profile-specific packages
  ranger
  lazygit
];
```

### Creating Package Groups
Organize related packages in `common.nix`:
```nix
let
  devTools = with pkgs; [
    gcc
    python3
    nodejs
    rustc
  ];
  
  networkTools = with pkgs; [
    nmap
    wireshark
    tcpdump
  ];
in {
  environment.systemPackages = devTools ++ networkTools ++ (with pkgs; [
    vim
    git
  ]);
}
```

## 🔧 System Configuration

### Kernel Options

#### Change Kernel Version
In `common.nix`:
```nix
# Default (CachyOS)
boot.kernelPackages = pkgs.linuxPackages_cachyos;

# Alternatives:
boot.kernelPackages = pkgs.linuxPackages_latest;     # Latest mainline
boot.kernelPackages = pkgs.linuxPackages_zen;        # Zen kernel
boot.kernelPackages = pkgs.linuxPackages_lts;        # LTS kernel
boot.kernelPackages = pkgs.linuxPackages_hardened;   # Security-focused
```

#### Kernel Parameters
```nix
boot.kernelParams = [
  "quiet"
  "splash"
  "mitigations=off"  # Performance (reduces security)
  "zswap.enabled=1"
  "zswap.compressor=zstd"
];
```

#### Kernel Modules
```nix
boot.initrd.availableKernelModules = [ "nvme" "xhci_pci" "ahci" ];
boot.kernelModules = [ "kvm-amd" "v4l2loopback" ];
boot.extraModulePackages = with config.boot.kernelPackages; [
  v4l2loopback
];
```

### Filesystem Support
```nix
boot.supportedFilesystems = [ 
  "ntfs"     # Windows compatibility
  "exfat"    # USB drives
  "nfs"      # Network filesystems
  "cifs"     # SMB/CIFS shares
];
```

### Services Configuration

#### Enable Additional Services
```nix
services = {
  # SSH with custom settings
  openssh = {
    enable = true;
    settings = {
      PermitRootLogin = "no";
      PasswordAuthentication = false;
    };
  };
  
  # Automatic upgrades
  system.autoUpgrade.enable = true;
  
  # Printing
  printing.enable = true;
  
  # Docker
  docker.enable = true;
};
```

## 🎨 Desktop Environment Customization

### GNOME Configuration
In `gnome/default.nix`:
```nix
services.xserver = {
  enable = true;
  displayManager.gdm = {
    enable = true;
    wayland = true;
  };
  desktopManager.gnome.enable = true;
};

# GNOME packages
environment.gnome.excludePackages = with pkgs.gnome; [
  cheese      # Remove unwanted apps
  gnome-music
  epiphany    # Remove default browser
];

environment.systemPackages = with pkgs; [
  gnome.gnome-tweaks
  gnomeExtensions.dash-to-dock
  gnomeExtensions.appindicator
];
```

### COSMIC Configuration
In `cosmic/cosmic.nix`:
```nix
services.desktopManager.cosmic.enable = true;
services.displayManager.cosmic-greeter.enable = true;

# COSMIC-specific settings
programs.cosmic-settings.enable = true;
```

## 📜 Adding Custom Scripts

### Method 1: Direct Installation
Create `scripts/custom/` directory and add scripts:
```bash
mkdir -p scripts/custom
cat > scripts/custom/backup-system.sh << 'EOF'
#!/usr/bin/env bash
# Your custom backup script
rsync -aHAXxv / /backup/
EOF
chmod +x scripts/custom/*.sh
```

### Method 2: Nix Derivation
In your profile's `default.nix`:
```nix
let
  customScripts = pkgs.stdenv.mkDerivation {
    pname = "custom-scripts";
    version = "1.0";
    src = ./scripts/custom;
    
    installPhase = ''
      mkdir -p $out/bin
      cp * $out/bin/
      chmod +x $out/bin/*
    '';
  };
in {
  environment.systemPackages = [ customScripts ];
}
```

### Method 3: Write Scripts in Nix
```nix
let
  myBackupScript = pkgs.writeScriptBin "backup-system" ''
    #!${pkgs.bash}/bin/bash
    set -euo pipefail
    
    echo "Starting system backup..."
    ${pkgs.rsync}/bin/rsync -aHAXxv / /backup/
    echo "Backup complete!"
  '';
in {
  environment.systemPackages = [ myBackupScript ];
}
```

## 🌐 Network Configuration

### WiFi Networks
Pre-configure WiFi connections:
```nix
networking.wireless = {
  enable = true;
  networks = {
    "HomeNetwork" = {
      psk = "password123";
    };
    "Work" = {
      psk = "workpass456";
    };
  };
};
```

### Static IP
```nix
networking = {
  interfaces.eth0 = {
    ipv4.addresses = [{
      address = "192.168.1.100";
      prefixLength = 24;
    }];
  };
  defaultGateway = "192.168.1.1";
  nameservers = [ "8.8.8.8" "8.8.4.4" ];
};
```

### VPN Configuration
```nix
services.openvpn.servers = {
  myVPN = {
    config = '' 
      client
      dev tun
      proto udp
      remote vpn.example.com 1194
      # ... rest of OpenVPN config
    '';
  };
};
```

## 👤 User Configuration

### Pre-configured Users
```nix
users.users = {
  admin = {
    isNormalUser = true;
    extraGroups = [ "wheel" "networkmanager" "docker" ];
    initialPassword = "changeme";  # Force password change
    openssh.authorizedKeys.keys = [
      "ssh-rsa AAAAB3... your-key"
    ];
  };
  
  guest = {
    isNormalUser = true;
    extraGroups = [ "audio" "video" ];
    initialPassword = "guest";
  };
};
```

### Auto-login (Live ISO)
```nix
services.xserver.displayManager.autoLogin = {
  enable = true;
  user = "nixos";
};
```

## 🔐 Security Hardening

### Firewall Rules
```nix
networking.firewall = {
  enable = true;
  allowedTCPPorts = [ 22 80 443 ];
  allowedUDPPorts = [ 53 ];
  
  # Per-interface rules
  interfaces.eth0 = {
    allowedTCPPorts = [ 8080 ];
  };
};
```

### AppArmor/SELinux
```nix
security.apparmor.enable = true;
# or
security.selinux.enable = true;
```

## 🎯 Creating a New Profile

### Step 1: Create Profile Directory
```bash
mkdir -p myprofile
```

### Step 2: Create Profile Configuration
`myprofile/default.nix`:
```nix
{ config, pkgs, lib, ... }:

{
  imports = [
    ../common.nix
    ../recovery/recovery-tools.nix
  ];
  
  # Your custom configuration
  services.xserver.enable = true;
  services.xserver.windowManager.i3.enable = true;
  
  environment.systemPackages = with pkgs; [
    firefox
    alacritty
    rofi
  ];
  
  # ISO-specific settings
  isoImage.isoName = "nixos-myprofile.iso";
}
```

### Step 3: Add to flake.nix
```nix
nixosConfigurations = {
  nixos-myprofile = nixpkgs.lib.nixosSystem {
    inherit system;
    modules = [
      ./myprofile/default.nix
      # ... other modules
    ];
  };
};
```

### Step 4: Build Your Profile
```bash
nix build .#nixosConfigurations.nixos-myprofile.config.system.build.isoImage
```

## 📝 Configuration Templates

### Development ISO
```nix
# dev-profile/default.nix
{ config, pkgs, ... }:

{
  imports = [ ../common.nix ];
  
  environment.systemPackages = with pkgs; [
    # Editors
    vscode neovim emacs
    
    # Languages
    gcc python3 nodejs rustc go
    
    # Tools
    git docker podman
    
    # Databases
    postgresql mysql sqlite
  ];
  
  services.docker.enable = true;
  virtualisation.podman.enable = true;
}
```

### Pentesting ISO
```nix
# pentest-profile/default.nix
{ config, pkgs, ... }:

{
  imports = [ ../common.nix ];
  
  environment.systemPackages = with pkgs; [
    # Network tools
    nmap masscan wireshark
    
    # Web tools
    burpsuite nikto sqlmap
    
    # Exploitation
    metasploit john hashcat
    
    # Reverse engineering
    ghidra radare2
  ];
}
```

## 🚀 Advanced Tips

### Overlays for Custom Packages
```nix
nixpkgs.overlays = [
  (final: prev: {
    myapp = prev.callPackage ./pkgs/myapp { };
  })
];
```

### Binary Cache Configuration
```nix
nix.settings = {
  substituters = [
    "https://cache.nixos.org"
    "https://nix-community.cachix.org"
    "https://mycache.cachix.org"  # Your cache
  ];
  trusted-public-keys = [
    "mycache.cachix.org-1:key..."
  ];
};
```

### Optimizing ISO Size
```nix
# Exclude documentation
documentation.enable = false;
documentation.nixos.enable = false;

# Exclude unused firmware
hardware.enableRedistributableFirmware = false;

# Minimal fonts
fonts.fonts = with pkgs; [
  dejavu_fonts
];
```

## 📚 Resources

- [NixOS Options Search](https://search.nixos.org/options)
- [Nixpkgs Search](https://search.nixos.org/packages)
- [NixOS Manual](https://nixos.org/manual/nixos/stable/)
- [Nix Pills](https://nixos.org/guides/nix-pills/)

---

*Back to [Home](Home) | Next: [Troubleshooting](Troubleshooting)*
