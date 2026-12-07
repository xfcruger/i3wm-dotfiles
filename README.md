# i3wm-dotfiles

## Installation

To install these dotfiles and required packages, run the following commands in your terminal:

```bash
git clone https://github.com
cd i3wm-dotfiles
chmod +x onestep.sh twostep.sh
sudo ./onestep.sh
./twostep.sh
```

> **Note:** Intended for [CachyOS](https://cachyos.org) or other Arch-based distributions.
> 
> Special thanks to **@litebiter** for support.

---

# Usage

## Fastfetch
To launch Fastfetch with the custom configuration, run:
```bash
fastfetch --config ~/.config/fastfetch/fastfetch.jsonc
```

---

# Keybinds

## System & Media
- `Super + C` — Reload `i3` configuration
- `Super + R` — Restart `i3`
- `Super + P` — Exit the `i3` session
- `XF86AudioRaiseVolume` or `Fn + F3` — Increase volume by 5%
- `XF86AudioLowerVolume` or `Fn + F2` — Decrease volume by 5%
- `XF86AudioMute` or `Fn + F4` — Mute/unmute default audio device

## Window & Application Management
- `Super + Return` (or `Enter`) — Open Kitty (terminal)
- `Super + D` — Open Rofi (application launcher)
- `Super + T` — Open Thunar (file manager)
- `Super + H` — Open Helium (browser)
- `Alt + Tab` — Switch between windows

## Screenshots
- `Super + Shift + D` — Capture full screen and copy to clipboard
- `Super + Shift + S` — Select an area or window to capture and copy to clipboard

## Focus & Navigation
- `Super + {Left, Down, Up, Right}` — Move focus to the neighboring window
- `Super + Shift + {Left, Down, Up, Right}` — Swap focused window with the neighboring window
- `Super + {1-9, 0}` — Switch to workspace (1–10)
- `Super + Shift + {1-9, 0}` — Send focused window to workspace (1–10)

## Layout & Tiling Controls
- `Super + H` — Split horizontally
- `Super + V` — Split vertically
- `Super + F` — Toggle fullscreen mode
- `Super + S` — Switch to stacking layout
- `Super + W` — Switch to tabbed layout
- `Super + L` — Toggle split direction
- `Super + Shift + Space` — Toggle floating mode
- `Super + Space` — Switch focus between tiling and floating layers

## Window Resizing Mode
Press `Super + Z` to enter **Resize Mode** (use `Return` or `Escape` to exit):
- `Right` — Shrink width
- `Left` — Grow width
- `Up` — Grow height
- `Down` — Shrink height

---

# Packages List

## Installed via `pacman`:
- **i3-wm** — X11 window manager
- **rofi** — Application launcher
- **udiskie** — Automounter for removable media
- **udisks2** — Disk management service
- **polybar** — Customizable status bar
- **dunst** — Notification daemon
- **kitty** — Fast, GPU-accelerated terminal emulator
- **maim** — Command-line screenshot utility
- **feh** — Lightweight image viewer and wallpaper setter
- **xclip** — Command-line clipboard utility
- **fastfetch** — System information tool
- **xorg-xsetroot** — Utility to customize the X11 root window and cursor
- **xorg-xrandr** — Utility to manage screen resolutions and refresh rates
- **xorg-xinit** — Tool to manually start the Xorg display server
- **xorg-server** — Xorg display server
- **base-devel** — Basic tools for building Arch Linux packages
- **ly** — Lightweight TUI display manager

## Installed via `git`:
- **paru** — Feature-packed AUR helper and pacman wrapper

## Installed via `paru`:
- **picom-ftlabs-git** — Picom fork with window animations

---

# Wallpaper Preview
![Wallpaper](wall.jpg)
