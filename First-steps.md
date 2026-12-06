# First steps

This page explains the window: where things are, how to change the theme, scale and language, and the shortcuts that save clicks.

## The window in three parts

```
┌──────────────┬─────────────────────────────────────────────┐
│ LINUX        │  Page title                                 │
│ EXPLODE      │  a line saying where the data comes from    │
│              │                                             │
│ System       │  cards with the numbers                     │
│ Sensors      │                                             │
│ Disks        │                                             │
│ Benchmark    │                                             │
│ Stress       │                                             │
│ Network      │                                             │
│ Devices      │                                             │
│ Report       │                                             │
│              │                                             │
│ Theme        │                                             │
│ Language     │                                             │
│ Scale        │                                             │
└──────────────┴─────────────────────────────────────────────┘
```

- **Sidebar (left)** — navigation between the eight pages, and below that the theme, language and scale.
- **Header** — the page name and a line saying where the data comes from (for example, `/sys/class/hwmon … direct reading, no root`). It's the app's promise: every number has a source.
- **Content** — cards. Each card answers a question; the ones measuring live update on their own, once per second.

## Light or dark theme

The **Theme** button toggles between light and dark. The choice is saved and applies immediately, without restarting.

## Interface scale

The **A — A** slider changes the size of everything between **85 % and 135 %**. Useful for small screens or if you prefer larger text. Text and graphics scale together.

## Language

The selector shows **Português**, **Español** and **English**. The application **always opens in Portuguese** — even if the rest of the system is in English — and only changes when you choose another language. The choice is saved and numbers and dates follow the language (for example, `3,89 GHz` in Portuguese and `3.89 GHz` in English).

> **In plain language:** if one day you open the app and it's in another language, click the selector below, on the left, and choose **Português**.

## Keyboard shortcuts

| Shortcut | What it does |
|----------|--------------|
| `Ctrl+1` | System |
| `Ctrl+2` | Sensors |
| `Ctrl+3` | Disks |
| `Ctrl+4` | Benchmark |
| `Ctrl+5` | Stress |
| `Ctrl+6` | Network |
| `Ctrl+7` | Devices |
| `Ctrl+8` | Report |
| `Ctrl+=` / `Ctrl+-` | Increase / decrease scale |
| `Ctrl+0` | Reset scale |
| `Ctrl+Q` | Quit the application |

## Tray icon

If your environment has a tray (KDE, niri+noctalia, GNOME with extension), an icon appears with CPU and GPU temperatures and measured consumption. The menu has **Open window**, **Sensors**, **Devices**, **Stop all stress**, **Hide to tray** and **Quit**.

- Closing the window **hides to tray** — normal behavior for a monitor. To quit for good, use `Ctrl+Q` or **Quit**.
- Without a tray, the window opens normally and the icon simply doesn't exist.

## Where settings and data are stored

| What | Where (outside Flatpak) | Inside Flatpak |
|------|------------------------|----------------|
| Configuration (theme, scale, language, limits, tariff) | `~/.config/linux-explode/config.json` | `~/.var/app/pt.linuxexplode.LinuxExplode/.config/linux-explode/config.json` |
| Benchmark history | `~/.local/share/linux-explode/historico.db` | `…/.local/share/linux-explode/historico.db` |
| Recorded sessions (CSV) | `~/.local/share/linux-explode/sessoes/` | `…/.local/share/linux-explode/sessoes/` |
| Stress reports | `~/linux-explode-relatorios/` | same, inside the home visible in the sandbox |

On Flatpak the data folder is persisted (`--persist=.local/share/linux-explode`), so history **is not lost** when you close the application.

## Next step

Choose a page from the sidebar — or start with [Sensors](Sensors), which answers everyday questions.
