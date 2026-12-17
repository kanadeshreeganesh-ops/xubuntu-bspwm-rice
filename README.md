<div align="center">

# Xubuntu (XFCE + bspwm) Rice

![OS](https://img.shields.io/badge/OS-Xubuntu%2026.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![WM](https://img.shields.io/badge/WM-bspwm-1793D1?style=for-the-badge)
![Bar](https://img.shields.io/badge/Bar-Polybar-2E3440?style=for-the-badge)
![Shell](https://img.shields.io/badge/Shell-Zsh-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)

> **My first Linux rice** — engineered for minimal overhead, responsive tiling, and all-day battery life without sacrificing aesthetics.

![Desktop Preview](screenshots/desktop.png)

</div>

---

## Philosophy

Most setups trade performance for eye candy. This repo is my first deep dive into Linux window management and compositor tuning—balancing **XFCE's reliability** for daily workflows with a **lightweight `bspwm` environment** optimized for 8 GB RAM hardware.

- **Compositor efficiency:** `picom` pinned to the `xrender` backend with background blur disabled to cut GPU/CPU overhead.
- **Zero-bloat approach:** Clean `sxhkd` keybinds, modular `polybar` layout, and exported `xfconf` channel dumps for reproducible XFCE tweaks.
- **Live-reload friendly:** Fast config iteration without full session restarts.

---

## Screenshots

| Clean Desktop | Screenshot 2 | Screenshot 3 |
| :---: | :---: | :---: |
| ![Desktop](screenshots/desktop.png) | ![Screenshot 2](screenshots/Screenshot_2026-.png) | ![Screenshot 3](screenshots/Screenshot_2026-12-17_20-14-29.png) |

---

## System Info

| Component | Details |
| :--- | :--- |
| **OS** | Xubuntu 26.04 LTS |
| **Window Manager** | `bspwm` / `xfwm4` (XFCE) |
| **Hotkey Daemon** | `sxhkd` |
| **Status Bar** | `polybar` |
| **Compositor** | `picom` (`xrender` backend, blur off) |
| **Shell** | `zsh` |

## What's Included

- `.config/bspwm/` — window manager rules & startup (`bspwmrc`)
- `.config/sxhkd/` — keyboard-driven workflow (`sxhkdrc`)
- `.config/polybar/` — status bar config & themes
- `.config/picom/` — tuned compositor settings
- `.config/xfce4/` — XFCE panel, terminal & session configs
- `.zshrc` — Zsh configuration & aliases
- `xfconf-dumps/` — exported `xfconf-query` settings

## Quick Install

```bash
git clone [https://github.com/kanadeshreeganesh-ops/xubuntu-bspwm-rice.git](https://github.com/kanadeshreeganesh-ops/xubuntu-bspwm-rice.git) ~/rice-repo
cd ~/rice-repo

mkdir -p ~/.config-backup
cp -r ~/.config/{bspwm,sxhkd,polybar,picom,xfce4} ~/.config-backup/ 2>/dev/null || true

cp -r .config/* ~/.config/
cp .zshrc ~/
chmod +x ~/.config/bspwm/bspwmrc
