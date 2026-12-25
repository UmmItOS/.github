<p align="center">
  <img src="https://raw.githubusercontent.com/UmmItOS/resources/main/UmmItOS-Icon.png" alt="UmmItOS logo" width="140">
</p>

<h1 align="center">UmmItOS</h1>

<p align="center">
  <b>An Arch Linux + Hyprland desktop from Hong Kong, with its own shell.</b>
</p>

<p align="center">
  <a href="https://github.com/UmmItOS/UmmItOS/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/UmmItOS/UmmItOS?style=for-the-badge&logo=linux&logoColor=white&label=Version&color=7c3aed"></a>
  <a href="https://docs.ummit.dev"><img alt="Documentation" src="https://img.shields.io/badge/Docs-docs.ummit.dev-7c3aed?style=for-the-badge"></a>
  <a href="https://github.com/UmmItOS/UmmItOS/blob/master/LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/License-AGPL--3.0-7c3aed?style=for-the-badge"></a>
  <a href="https://archlinux.org"><img alt="Base: Arch Linux" src="https://img.shields.io/badge/Arch_Linux-1793d1?style=for-the-badge&logo=arch-linux&logoColor=white&label=Base"></a>
  <a href="https://hypr.land"><img alt="WM: Hyprland" src="https://img.shields.io/badge/Hyprland-58e1ff?style=for-the-badge&logo=hyprland&logoColor=black&label=WM"></a>
</p>

UmmItOS is a terminal installer and a set of dotfiles that turn Arch Linux into a complete Hyprland desktop. The bar, launcher, notifications, lock screen and settings are all one shell, written in QML on [Quickshell](https://quickshell.org).

## What you get

- **One desktop shell**: bar, launcher, clipboard, notifications, dashboard, wallpaper picker, Alt+Tab switcher, lock screen and settings.
- **Built-in tools**: screenshots with a gallery that can search the text inside them, screen recording, QR scanner, drawing on the screen, display setup and a health check.
- **Three languages**: English, 廣東話 and 台灣華語.
- **A matching login screen**: greetd with a QML greeter.
- **Hyprland configured in Lua**, plus kitty, yazi, Neovim (NvChad) and zsh ready to use.

## Install

You need Arch Linux or an Arch-based distro such as EndeavourOS, a normal user account (not root), and an AMD or Intel GPU. Intel support is new and not yet tested on real hardware. NVIDIA is not supported.

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/UmmItOS/UmmItOS/HEAD/setup.sh)
```

<p align="center">
  <img src="https://raw.githubusercontent.com/UmmItOS/website/master/public/docs-installer.png" alt="The installer's checklist: main packages, GPU packages, laptop packages, SF Pro font, oh-my-zsh, dotfiles and login screen" width="640">
</p>

You choose which steps to run. The installer asks before it overwrites a config you already have, but it doesn't back it up, so save your own dotfiles first.

Starting from an empty disk, or want full disk encryption? Follow the [installation guide](https://docs.ummit.dev/docs/Installation).

## First keys to know

| Keys | Action |
|---|---|
| <kbd>Super</kbd> + <kbd>/</kbd> | Show every shortcut |
| <kbd>Super</kbd> + <kbd>Enter</kbd> | Launcher |
| <kbd>Super</kbd> + <kbd>T</kbd> | Terminal |
| <kbd>Super</kbd> + <kbd>C</kbd> | Close window |
| <kbd>Super</kbd> + <kbd>X</kbd> | Session menu |

## Repositories

| Repository | What it holds |
|---|---|
| [UmmItOS](https://github.com/UmmItOS/UmmItOS) | The installer, the dotfiles and the desktop shell |
| [website](https://github.com/UmmItOS/website) | Source of [docs.ummit.dev](https://docs.ummit.dev) |
| [packages](https://github.com/UmmItOS/packages) | PKGBUILDs for security tools |
| [apple-font](https://github.com/UmmItOS/apple-font) | Installs Apple's SF Pro font from Apple's own server |
| [wallpaper](https://github.com/UmmItOS/wallpaper) | Wallpaper archive |
| [resources](https://github.com/UmmItOS/resources) | Logo and icons |

Found a bug or want to help? [Open an issue](https://github.com/UmmItOS/UmmItOS/issues) or read the [contributing guidelines](https://github.com/UmmItOS/UmmItOS/blob/master/DOCS/CONTRIBUTING.md).
