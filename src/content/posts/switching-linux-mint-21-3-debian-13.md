---
title: "Why I Switched from Linux Mint to Debian 13"
description: "After three-plus years on Linux Mint, I traded Mint's conveniences for Debian 13 'trixie': fewer layers, a minimal install, and free software as a principle."
author: Domenico Tenace
date: "2026-11-30"
image:
  url: "/images/posts/Switch_To_Debian.webp"
  alt: "Why I Switched from Linux Mint to Debian 13"
---

   <img src="/images/posts/Switch_To_Debian.webp" alt="Why I Switched from Linux Mint to Debian 13" width="1536" height="672" class="post__image" fetchpriority="high" decoding="async">

## Overview

There comes a point in every Linux journey where the distro that taught you everything starts making a few too many decisions for you. After more than three years on Linux Mint (21.3 "Virginia", still on my machine today), I've reached that point. Mint made me comfortable with Linux. Now that I'm standing on my own, I want the layers underneath to be ones I fully understand and control.

My new home is [Debian 13 "trixie"](https://www.debian.org/releases/stable/), released in August 2025 and now at 13.8, so mature and battle-tested rather than a day-one bet. Four reasons drove the decision: predictable releases, a platform that suits a developer, real customizability without a pile of preinstalled packages, and a free-software philosophy that goes deeper than marketing.

Here's the reasoning, and how the switch went. Let's dive in!

---

## What Is Debian 13 "trixie"?

Debian 13 "trixie" is the current stable release of Debian, the universal operating system built by volunteers since 1993, and the project Ubuntu (and therefore Mint) is derived from.

- **[Released on August 9, 2025](https://www.debian.org/News/2025/20250809)**, with 69,830 packages in the archive
- **Linux 6.12 LTS kernel**, KDE Plasma 6.3, GNOME 48, Xfce 4.20 and the other usual desktops
- **Five years of support**: three years of full support (until August 2028) plus two years of Long Term Support (until June 2030)
- **Toolchain frozen at solid versions**: GCC 14.2, Python 3.13, PostgreSQL 17, OpenJDK 21, Rustc 1.85
- First release with official **riscv64** support

What matters most to me: Debian has no corporate owner. Around a thousand volunteer developers produce it, and the trademark is held by [Software in the Public Interest](https://www.debian.org/trademark). The roadmap answers to a constitution and a vote, not to a quarterly earnings call.

---

## Why I Switched

**Rock-solid by design.** Debian's "stable" is an engineering process, not an adjective: the testing branch is progressively frozen; only release-critical fixes get in, and after release the system changes almost exclusively through security advisories and point releases. Mint 21.3 is an LTS release [supported until April 2027](https://www.linuxmint.com/rel_virginia_cinnamon.php) on an Ubuntu 22.04 base; trixie is supported until 2030. My OS is a work tool, and I want to stop thinking about it.

**A serious dev platform.** The [`debian` Docker Official Image](https://hub.docker.com/_/debian) counts over a billion pulls, and the frozen toolchain makes stable a fixed, predictable target to build and test against.

Mint sits on Ubuntu, Ubuntu is a [Debian derivative](https://www.debian.org/misc/children-distros), so `apt`, `dpkg` and three years of muscle memory carry over unchanged. I've moved closer to the source, not away from home.

**Minimal and mine.** Mint ships a complete experience out of the box: Cinnamon, the X-apps, multimedia codecs, its own update and driver managers. Exactly what I needed three years ago. Today I want to choose every component myself: Debian's [netinst image](https://www.debian.org/distrib/netinst) (758 MB as I write) contains the installer plus a small core system, and everything else, including whether I want a desktop at all, is my call during installation. Start clean, add only what I use.

**Free software as a principle.** Debian's [Social Contract](https://www.debian.org/social_contract), with the DFSG (Debian Free Software Guidelines) at its core, has defined the project since 1997; the DFSG even became the basis of the Open Source Definition. What convinced me this is a living principle rather than a plaque on the wall: in 2022 the project held a [general resolution on non-free firmware](https://www.debian.org/vote/2022/vote_003) and voted, by supermajority, to amend the Social Contract itself so official images could ship the firmware real hardware needs. Principled but pragmatic, and decided in the open.

---

## What I Gave Up

Honesty first: this switch wasn't free.

**Mint's conveniences.** Update Manager, Driver Manager, the Software Manager, the X-apps, codecs working out of the box. KDE Discover plus Flatpak covers most of it, but Mint's tooling is genuinely good and I noticed its absence.

**Cinnamon muscle memory.** I've gone with KDE Plasma 6.3, which is a different workflow entirely. (If you want to keep Cinnamon, Debian ships a [Cinnamon live image](https://www.debian.org/CD/live/), but I'm deliberately using the switch to learn a new desktop.)

**Fresh app versions.** Stable freezes application versions for the release's lifetime. My mitigation: [trixie-backports](https://backports.debian.org/) for selected packages, Flatpak for the desktop apps I want current.

**Hand-holding at install time.** Debian can now be installed in [78 languages](https://www.debian.org/News/2025/20250809), and the live images ship Calamares next to debian-installer, but this is not a five-click Mint install. I budgeted an evening, not twenty minutes.

---

## How I Did It

There's no supported in-place path from Mint to Debian: Debian only supports upgrades from bookworm to trixie, so this was a clean install. My checklist, and yours if you're making the same jump.

Requirements: a USB stick of at least 1 GB (the netinst is 758 MB), an external disk for the backup, one evening.

1. **Back up from Mint**, following Debian's own [upgrade checklist](https://www.debian.org/News/2025/20250809): `/etc`, the dpkg state, the full package list, then your home directory:

    ```bash
    # Debian's upgrade checklist: config, dpkg state, package list
    sudo tar -cvpzf /mnt/backup/etc-$(date +%F).tar.gz /etc /var/lib/dpkg /var/lib/apt/extended_states
    dpkg --get-selections '*' > ~/package-selections.txt

    # Full home backup (dotfiles included) to an external disk
    sudo tar -cvpzf /mnt/backup/home-$(date +%F).tar.gz "$HOME"
    ```

    Both archives restore from `/`: `sudo tar -xvpzf <file> -C /`.

2. **Download an image** from [debian.org/download](https://www.debian.org/download): the netinst for a minimal build, or the KDE Plasma live image to try the desktop first and install through Calamares. Non-free firmware has been included since the 2022 vote, so most Wi-Fi hardware works out of the box.
3. **Install clean**, then restore your home and reinstall only what you actually need, since the selections file is a reference, not an order to reinstall everything.
4. **Post-install**: enable `trixie-backports`, install Flatpak with its Discover backend (`sudo apt install flatpak plasma-discover-backend-flatpak`), and add Flathub for the apps you want fresh.

The official [Installation Guide](https://www.debian.org/releases/trixie/installmanual) and [Release Notes](https://www.debian.org/releases/trixie/releasenotes) stayed open on my second screen throughout. If you've already made this jump, tell me in the comments what I might have forgotten, and I'll answer yours.

---

## Final Thoughts

Mint was the right teacher: three years of a system that never got in my way while I learned how Linux actually works. Debian is the long-term home: the same ecosystem with fewer layers in between, run by people who treat software freedom as a constitution rather than a feature list. (And yes, Mint itself maintains [LMDE](https://www.linuxmint.com/download_lmde.php), an edition with a Debian package base, but since I was moving anyway, I went straight to the source.)

If you're a Mint user feeling the same itch, trixie at 13.8 is a good moment to jump. My work machine now runs Debian 13; I'll write again once a few point releases have gone by. 
Happy hacking!
