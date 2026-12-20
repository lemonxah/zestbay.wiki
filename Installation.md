The [official website](https://zestworx.com/zestbay) has the same install steps with a short overview of the features.

<table>
  <tr><th>Where</th><th>Version</th></tr>
  <tr><td><a href="https://github.com/lemonxah/zestbay/releases/latest">Latest release</a> <sub>AppImage, Fedora RPM, Debian 12/13 .deb</sub></td><td><a href="https://github.com/lemonxah/zestbay/releases/latest"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flemonxah%2Fzestbay%2Fbadges%2Frelease.json" alt="Latest release version"></a></td></tr>
  <tr><td><a href="https://launchpad.net/~lemonxah/+archive/ubuntu/tools">Ubuntu 24.04</a> <sub>PPA</sub></td><td><a href="https://launchpad.net/~lemonxah/+archive/ubuntu/tools"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flemonxah%2Fzestbay%2Fbadges%2Fubuntu-24.04.json" alt="Ubuntu 24.04 version"></a></td></tr>
  <tr><td><a href="https://launchpad.net/~lemonxah/+archive/ubuntu/tools">Ubuntu 26.04</a> <sub>PPA</sub></td><td><a href="https://launchpad.net/~lemonxah/+archive/ubuntu/tools"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flemonxah%2Fzestbay%2Fbadges%2Fubuntu-26.04.json" alt="Ubuntu 26.04 version"></a></td></tr>
  <tr><td><a href="https://archlinux.org/packages/extra/x86_64/zestbay/">Arch Linux</a> <sub>extra</sub></td><td><a href="https://archlinux.org/packages/extra/x86_64/zestbay/"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flemonxah%2Fzestbay%2Fbadges%2Farch.json" alt="Arch Linux version"></a></td></tr>
  <tr><td><a href="https://packages.cachyos.org/package/cachyos-extra-v3/x86_64_v3/zestbay">CachyOS</a> <sub>cachyos-extra</sub></td><td><a href="https://packages.cachyos.org/package/cachyos-extra-v3/x86_64_v3/zestbay"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flemonxah%2Fzestbay%2Fbadges%2Fcachyos.json" alt="CachyOS version"></a></td></tr>
  <tr><td><a href="https://archlinux.org/packages/extra/x86_64/zestbay/">EndeavourOS</a> <sub>Arch extra</sub></td><td><a href="https://archlinux.org/packages/extra/x86_64/zestbay/"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flemonxah%2Fzestbay%2Fbadges%2Fendeavouros.json" alt="EndeavourOS version"></a></td></tr>
  <tr><td><a href="https://manjaristas.org/branch_compare?q=zestbay">Manjaro</a> <sub>stable</sub></td><td><a href="https://manjaristas.org/branch_compare?q=zestbay"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flemonxah%2Fzestbay%2Fbadges%2Fmanjaro-stable.json" alt="Manjaro stable version"></a></td></tr>
  <tr><td><a href="https://manjaristas.org/branch_compare?q=zestbay">Manjaro</a> <sub>unstable</sub></td><td><a href="https://manjaristas.org/branch_compare?q=zestbay"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flemonxah%2Fzestbay%2Fbadges%2Fmanjaro-unstable.json" alt="Manjaro unstable version"></a></td></tr>
  <tr><td><a href="https://copr.fedorainfracloud.org/coprs/ycollet/audinux/package/zestbay/">Fedora</a> <sub>Audinux COPR</sub></td><td><a href="https://copr.fedorainfracloud.org/coprs/ycollet/audinux/package/zestbay/"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flemonxah%2Fzestbay%2Fbadges%2Ffedora-audinux.json" alt="Fedora version"></a></td></tr>
</table>

<p><sub>Green is the latest release, red is behind it. Distro packages are kept up to date by their packagers.</sub></p>

## Ubuntu (PPA)

ZestBay is available from a Launchpad PPA for Ubuntu 24.04 LTS and 26.04 LTS
(and derivatives such as Linux Mint and Pop!_OS). Launchpad builds it against
each release's own libraries, so it installs cleanly on both.

```bash
sudo add-apt-repository ppa:lemonxah/tools
sudo apt update
sudo apt install zestbay
sudo apt install zestins    # optional: ZestBay's own LV2 plugins
```

Updates then arrive through the normal `apt upgrade`. To remove it:
`sudo apt remove zestbay && sudo add-apt-repository --remove ppa:lemonxah/tools`.

PPA page: <https://launchpad.net/~lemonxah/+archive/ubuntu/tools>

## Debian

Download the `.deb` for your release from the
[latest release](https://github.com/lemonxah/zestbay/releases/latest)
(`zestbay_<version>-debian12_amd64.deb` for Debian 12 "bookworm",
`zestbay_<version>-debian13_amd64.deb` for Debian 13 "trixie") and install it
with apt, which pulls in the dependencies:

```bash
sudo apt install ./zestbay_<version>-debian13_amd64.deb
sudo apt install ./zestins_<version>-debian13_amd64.deb   # optional: ZestBay's own LV2 plugins
```

The package is built per release, so use the one that matches your Debian
version. It doesn't update through `apt upgrade`; download the new one for
each release.

## AppImage (any distro)

Each release has `zestbay-<version>-x86_64.AppImage`, one file that runs
without installing anything:

```bash
chmod +x zestbay-<version>-x86_64.AppImage
./zestbay-<version>-x86_64.AppImage
```

It runs on distros with glibc 2.39 or newer (Ubuntu 24.04, Debian 13, current
Fedora and Arch Linux, and later). It brings its own lilv and the Zestins,
and uses your system's PipeWire, Wayland, X11, Vulkan and OpenGL libraries,
and GTK3 when a plugin UI needs it, so plugin UIs load against the same GTK
as the plugins themselves. On a minimal system without them, install
`libvulkan1 libegl1 libxkbcommon0` (Debian/Ubuntu) or
`vulkan-loader mesa-libEGL libxkbcommon` (Fedora). Plugins are found in the usual folders (see
[Plugin folders](Installing-Plugins#where-to-put-plugins)). Each release
also has a `.zsync` file, so AppImage update tools can fetch only what
changed.

`pkg/appimage/build-appimage.sh` (`just appimage`) builds it in an Ubuntu
24.04 container.

## Nix

### Nix Flake

Requires [Nix](https://nixos.org/download/) with flakes [enabled](https://wiki.nixos.org/wiki/Flakes#Setup). This will pull from and compile the main branch:

```bash
# run directly
nix run 'github:lemonxah/zestbay?dir=pkg/nix'

# install default package
nix profile add 'github:lemonxah/zestbay?dir=pkg/nix'
```

### Home Manager With Flakes

This is for the [standalone setup](https://nix-community.github.io/home-manager/nix-flakes/standalone.html)
(the method to use home manager with flakes on distros other than NixOS and the
method for NixOS users to configure home manager separately from their NixOS
system configuration). The following is an example with the ZestBay flake added
as an input and the packages installed:

```nix
# flake.nix
{
  inputs = {
    nixpkgs.url = "github:nixos/nixpkgs/nixpkgs-unstable";
    home-manager.url = "github:nix-community/home-manager";
    zestbay.url = "github:lemonxah/zestbay?dir=pkg/nix";
  };

  outputs = inputs@{ nixpkgs, home-manager, zestbay, ... }: {
    homeConfigurations.jdoe = home-manager.lib.homeManagerConfiguration {
      pkgs = nixpkgs.legacyPackages.x86_64-linux;
      extraSpecialArgs = { inherit inputs; };
      modules = [ ./home.nix ];
    };
  };
}
```

```nix
# home.nix
{ inputs, pkgs, ... }: {
  home.packages = [
    inputs.zestbay.packages.x86_64-linux.default
    inputs.zestbay.packages.x86_64-linux.zestins
  ];
}
```

### NixOS with Flakes

```nix
# flake.nix
{
  inputs = {
    nixpkgs.url = "github:nixos/nixpkgs/nixpkgs-unstable";
    zestbay.url = "github:lemonxah/zestbay?dir=pkg/nix";
  };

  outputs = inputs@{ nixpkgs, zestbay, ... }: {
    nixosConfigurations = {
      hostname = nixpkgs.lib.nixosSystem {
        system = "x86_64-linux";
        specialArgs = { inherit inputs; };
        modules = [ ./configuration.nix ];
      };
    };
  };
}
```

```nix
# configuration.nix
{ config, pkgs, inputs, ... }: {
  # ...
  environment.systemPackages = with pkgs; [
    # ...
    inputs.zestbay.packages.x86_64-linux.default
    inputs.zestbay.packages.x86_64-linux.zestins
  ];
  # ...
}
```

### Finding the Zestins

ZestBay doesn't search the Nix folders by itself. To load the Zestins, or other
LV2 plugins installed with Nix, add their folder under **Preferences › Plugin
folders** (see [Your own folders](Installing-Plugins#your-own-folders)):

- **NixOS**: `/run/current-system/sw/lib/lv2`
- **Home Manager** or `nix profile`: `~/.nix-profile/lib/lv2`

## Other distributions

- **Arch Linux**: ZestBay is in the official Arch Linux `extra` repository:
  `sudo pacman -S zestbay`. It is no longer on the AUR; if you installed the
  AUR package before, the `extra` package replaces it. The `pkg/zestbay/` and
  `pkg/zestbay-git/` PKGBUILDs in this repo are only for building a tagged
  release or the latest commit yourself.
- **Fedora (Audinux)**: the [Audinux](https://copr.fedorainfracloud.org/coprs/ycollet/audinux/) COPR repository for audio software packages ZestBay for Fedora (x86_64 and aarch64): `sudo dnf copr enable ycollet/audinux` then `sudo dnf install zestbay`. It is maintained by its packager, so it can lag behind the latest release.
- **Fedora**: each release has `zestbay-<version>-1.fc<NN>.x86_64.rpm` and `zestins-<version>-1.fc<NN>.x86_64.rpm`, built for the current Fedora release: `sudo dnf install ./zestbay-*.rpm ./zestins-*.rpm`.
- **Zestins on Arch**: `zestins` on the AUR (e.g. `paru -S zestins`), or build `pkg/zestins/` (or `pkg/zestins-git/`) with `makepkg -si`.
- **Zestins on any distro**: each release has `zestins-<version>-x86_64-linux.tar.gz` with a prebuilt `zestins.lv2` bundle; copy it to `~/.lv2/` or `/usr/lib/lv2/`.
- **Fedora/RPM, Nix, and the Debian/PPA packaging**: in `pkg/rpm/`, `pkg/nix/` and `pkg/deb/` (the Debian source packaging the PPA builds from is in `pkg/deb/debian/`). `pkg/deb/build-zestins-deb.sh` and `pkg/rpm/build-zestins-rpm.sh` (`just zestins-deb`, `just zestins-rpm`) build the Zestins packages; the PPA builds both from the one source package.
- **From source**: see [Building from Source](Building-from-Source); `just install` builds and installs to `/usr`.

**Flatpak is not supported and never will be.** Use one of the packages above or build from source.
