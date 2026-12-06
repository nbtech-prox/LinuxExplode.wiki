# Common problems

Short answers to what usually goes wrong. If the problem isn't here, open an _issue_ in the repository with the result of `LinuxExplode --cli info` and, if possible, the HTML report.

## `command not found: LinuxExplode`

Flatpak doesn't put the program on the `PATH`. Use the full command:

```bash
flatpak run pt.linuxexplode.LinuxExplode --cli info
```

Or create the shortcut described in [Install](Install) (a file in `~/.local/bin`), and then you can write `LinuxExplode --cli info`.

## The application opened in another language

Click the selector below, on the left (**Português / Español / English**) and choose **Português**. The choice is saved. The app always opens in Portuguese until someone chooses another language.

## No temperatures appear

1. Check if sensors exist: `LinuxExplode --cli sensores`.
2. On a laptop or virtual machine there may be no CPU sensor. In that case the app says so.
3. On AMD the sensor is `k10temp`; on Intel, `coretemp`. If none are loaded, the app lists what the kernel has.

## Motherboard fans don't appear

The motherboard Super I/O chip needs a kernel driver. On this board (MSI MAG X870E) it's `nct6683`:

```bash
sudo modprobe nct6683 force=1
```

To make it permanent:

```bash
echo nct6683 | sudo tee /etc/modules-load.d/nct6683.conf
printf 'options nct6683 force=1\n' | sudo tee /etc/modprobe.d/nct6683.conf
```

On other boards it can be `nct6775`, `it87` or `f71882fg`. Without driver, the app doesn't invent fans.

## "No power reading" / energy at zero

The kernel hides energy counters (`energy_uj` is `0400 root`). Run once:

```bash
sudo ./permitir-energia.sh
```

See [Install](Install) to download the script.

## Disks without S.M.A.R.T. health

Missing `smartctl` (package **smartmontools**) or passwordless permission. The app shows the exact command — same as described in [Install](Install). Confirm the binary path (`/usr/bin/smartctl` or `/usr/sbin/smartctl`).

## Tray icon doesn't appear

The tray needs `StatusNotifierItem`/AppIndicator in the environment: KDE, niri+noctalia, or GNOME with extension. Without it the window opens normally, just no icon. To start without trying: `LINUXEXPLODE_SEM_BANDEJA=1`.

## GPU benchmark says "unavailable"

- Missing Vulkan driver (`vulkan-radeon`, `vulkan-intel`, `nvidia-utils`).
- The GPU has no compute queue (common on virtual machines and some ARM SoCs).
- Software devices (llvmpipe) are ignored on purpose: measuring GPU on CPU says nothing.

## Ray tracing says "unavailable"

The card or driver doesn't expose `VK_KHR_ray_query` (common on Polaris and GTX 10xx). Compute mode still works.

## FPS card is empty

1. Install MangoHud and create the folder: `mkdir -p ~/mangologs`.
2. Launch the game with `MANGOHUD=1 %command%` (Steam) or `MANGOHUD=1 mangohud <program>`.
3. On Flatpak, the folders `~/mangologs`, `~/.config/MangoHud` and `~/.local/share/MangoHud` are mounted read-only.

On Wayland there's no other way to read another application's FPS — the compositor doesn't expose them.

## About stress

- **Machine got slow and hot:** expected. The thermal guard stops everything at the chosen limit.
- **RAM stress won't start:** not enough free memory; the app always leaves 1 GB free and refuses instead of causing the OOM killer.
- **Disk gets slow:** the test writes and reads a large file. The file is deleted at the end.

## Suspend/resume doesn't work

- To suspend without password, `systemctl` must be in sudoers.
- To wake up alone, `rtcwake` must be in sudoers (the command in [Install](Install) includes both).
- Without `rtcwake`, the machine suspends but only wakes when you touch it — the card warns before.
- On virtual machines the kernel may not announce suspension; the app says so.

## Update fails

If you installed from a `.flatpak` file, the origin is local and without URL — the software manager may announce an update that fails. Use the signed repository:

```bash
flatpak remote-add --user --if-not-exists \
  --gpg-import=linux-explode-release.gpg \
  linuxexplode https://nbtech-prox.github.io/LinuxExplode/
flatpak update --user
```

## Lost history?

History lives in `~/.local/share/linux-explode/historico.db` (on Flatpak, `~/.var/app/pt.linuxexplode.LinuxExplode/.local/share/linux-explode/`). It's persisted between runs. If you delete the app with `--delete-data`, history goes with it.

## Window is small and text is cut

Use the scale (**A — A**, 85 % to 135 %) or maximize the window. The alerts card can now wrap to the next line precisely so text isn't cut.
