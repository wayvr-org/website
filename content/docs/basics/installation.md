---
title: "Installation"
bookIcon: "download"
weight: 2
description: "Install WayVR via AppImage, AUR, Homebrew-XR, Nix, or other package sources."
---

# Official Installation Methods

## AppImage

<span style="display: flex; align-items: center; gap: 8px">
  <img src="/icons/appimage.webp"/>
  <span>
    Download from <a href="https://github.com/wayvr-org/wayvr/releases">Releases</a> - Any distro <i>(x86_64 or aarch64)</i>
  </span>
</span>

## Arch Linux (AUR)

<span style="display: flex; align-items: center; gap: 8px">
  <img src="/icons/arch.webp"/>
  <span>
    <code>wayvr</code> or <code>wayvr-git</code> packages
  </span>
</span>

## Install script (Steam Frame / Linux desktop)

![Steam Frame logo](/icons/steam_frame.webp)
![Tux](/icons/tux.webp)

> [!note]
> Note: WayVR can only display apps and screens running on the device on which
> it's installed. If you're streaming to the Steam Frame from a PC (with e.g.
> WiVRn) and want to view apps on the PC, you should install WayVR on the PC.

Download [Installation script](https://wayvr.org/install.sh), or run this from your terminal:

```sh
curl -fsSl https://wayvr.org/install.sh | bash
```

To uninstall:

```
curl -fsSl https://wayvr.org/install.sh | bash -s -- --uninstall
```

# Community-maintained packages

<span style="display: flex; align-items: center; gap: 8px">
  <img src="/icons/gentoo.webp"/>
  <span>
    <b>Gentoo Linux (Guru)</b>: <code>app-misc/wayvr</code>
  </span>
</span>

<span style="display: flex; align-items: center; gap: 8px">
  <img src="/icons/homebrew.webp"/>
  <span>
    <a href="https://tangled.org/matrixfurry.com/homebrew-xr"><b>Homebrew-XR</b></a>: <code>wayvr</code> package - Any distro
  </span>
</span>

<span style="display: flex; align-items: center; gap: 8px">
  <img src="/icons/nixos.webp"/>
  <span>
    <b>Nix</b>: <code>wayvr</code> package from <a href="https://github.com/nix-community/nixpkgs-xr">nixpkgs-xr</a>
  </span>
</span>

See [README](https://github.com/wayvr-org/wayvr) for more information about installation instructions.

[Building from source](/docs/basics/building-from-source)
