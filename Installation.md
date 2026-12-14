The [official website](https://zestworx.com/zestbay) has the same install steps with a short overview of the features.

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
Fedora and Arch Linux, and later). It brings its own Qt, lilv and the
Zestins, and uses your system's PipeWire, X11 and OpenGL libraries, and GTK3
when a plugin UI needs it, so plugin UIs load against the same GTK as the
plugins themselves. On a minimal
system without `libOpenGL.so.0`, install `libopengl0` (Debian/Ubuntu) or
`libglvnd-opengl` (Fedora). Plugins are found in the usual folders (see
[Plugin folders](Installing-Plugins#where-to-put-plugins)). Each release
also has a `.zsync` file, so AppImage update tools can fetch only what
changed.

`pkg/appimage/build-appimage.sh` (`just appimage`) builds it in an Ubuntu
24.04 container.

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
