# Install

**LINUX EXPLODE** is distributed **Flatpak only**. That means you don't need to install .NET, libraries or drivers by hand: the package brings everything it needs and runs on any Linux distribution.

## What you need

| Item | Required? | What for |
|------|-----------|----------|
| A Linux distribution with **Flatpak** | Yes | the only way to install |
| Video driver with **Vulkan** | No | only for the GPU benchmark; without it the app says "unavailable" |
| **smartmontools** (`smartctl`) | No | disk health and self-test |
| **PipeWire** (`pw-top`, `pw-metadata`) | No | audio xruns and latency on the Devices page |
| An environment with a **tray** (StatusNotifier) | No | icon next to the clock; without it the window opens anyway |

## Install via repository (recommended)

The project publishes its own Flatpak repository, **GPG signed**, at `https://nbtech-prox.github.io/LinuxExplode/`. Add it once and from then on you get updates like any other application.

Open a terminal and paste:

```bash
curl -fsSLO https://nbtech-prox.github.io/LinuxExplode/linux-explode-release.gpg
flatpak remote-add --user --gpg-import=linux-explode-release.gpg \
  linuxexplode https://nbtech-prox.github.io/LinuxExplode/
flatpak install --user linuxexplode pt.linuxexplode.LinuxExplode
```

Then just open it from your applications menu (search for "Linux Explode") or with:

```bash
flatpak run pt.linuxexplode.LinuxExplode
```

> **In plain language:** `remote-add` is like telling your system "this store exists and is trustworthy"; the `.gpg` file is the signature that proves the packages really come from this project.

### Terminal shortcut (optional)

On Flatpak the program **is not on the `PATH`**: `LinuxExplode` responds "command not found". The full command is `flatpak run pt.linuxexplode.LinuxExplode`. To use the short form, create a shortcut:

```bash
mkdir -p ~/.local/bin
printf '#!/bin/sh\nexec flatpak run pt.linuxexplode.LinuxExplode "$@"\n' > ~/.local/bin/LinuxExplode
chmod +x ~/.local/bin/LinuxExplode
```

From then on, `LinuxExplode --cli info` works like any other command. (If `~/.local/bin` is not on your `PATH`, add `export PATH="$HOME/.local/bin:$PATH"` to your `~/.zshrc` or `~/.bashrc`.)

### Update

```bash
flatpak update --user
```

Or use your distribution's software manager, which will start showing LINUX EXPLODE in the updates list.

## Install from file

If you prefer to download the package from the releases page:

1. Go to https://github.com/nbtech-prox/LinuxExplode/releases/latest
2. Download `linux-explode.flatpak` (x86_64) or `linux-explode-aarch64.flatpak` (ARM64).
3. Install:

```bash
flatpak install --user ./linux-explode.flatpak
```

> A bundle installed this way is tied to a local origin **without URL**: the software manager may announce an update that fails. To update without problems, use the repository above.

## Uninstall

```bash
flatpak uninstall --user pt.linuxexplode.LinuxExplode
```

If you also want to delete the measurement history and settings:

```bash
flatpak uninstall --user --delete-data pt.linuxexplode.LinuxExplode
```

## Optional steps (do once)

None of these are required to use the application. Without them, the app works and **says what's missing** — it never invents numbers.

### 1. View CPU consumption (RAPL)

The kernel hides energy counters for security (`energy_uj` is `0400 root`). To make them readable, download the script from the repository and run it once:

```bash
curl -fsSLO https://raw.githubusercontent.com/nbtech-prox/LinuxExplode/main/permitir-energia.sh
chmod +x permitir-energia.sh
sudo ./permitir-energia.sh
```

To confirm, undo or check status:

```bash
sudo ./permitir-energia.sh --estado
sudo ./permitir-energia.sh --remover
```

Without this, the Sensors page shows GPU power and explains that CPU power needs permission.

### 2. Disk health (smartctl)

Install `smartmontools` from your distribution and give passwordless permission to `smartctl`:

```bash
echo "$USER ALL=(root) NOPASSWD: /usr/bin/smartctl, /usr/bin/rtcwake" | sudo tee /etc/sudoers.d/smartctl
sudo chmod 440 /etc/sudoers.d/smartctl
```

This also covers **rtcwake**, used in the suspend/resume test. If the `smartctl` path is different on your distribution (`/usr/sbin/smartctl`, for example), use that — the app itself shows the right command when permission is missing.

### 3. Game FPS (MangoHud)

If you want to see frames per second of a game, record a session with [MangoHud](https://github.com/flightlessmango/MangoHud):

```bash
mkdir -p ~/mangologs
```

And launch the game with `MANGOHUD=1 %command%` (Steam launch options) or `MANGOHUD=1 mangohud <program>`. The **FPS** card on the Benchmark page reads those files.

## Installation problems?

Go to [Common problems](Common-problems). Typical cases are: old Flatpak, missing Vulkan driver, and the tray icon not appearing.
