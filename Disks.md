# Disks

![Disks page](https://raw.githubusercontent.com/nbtech-prox/LinuxExplode/main/docs/wiki/pagina-discos.png)

Answers **"is my disk good or is it dying?"** — and lets you order the disk to test itself.

## What you see

One card per disk, with model, device (`/dev/nvme0n1`, `/dev/sda`), size, whether it's SSD or HDD, and health status (`Good`, `Caution`, `—`).

| Field | What it is |
|-------|------------|
| **Power-on hours** | total hours the disk has already worked (and the equivalent in days) |
| **Power cycles** | how many times it was turned on and off |
| **Wear** | percentage of life already consumed (SSD/NVMe) |
| **Reallocated sectors** | damaged sectors the disk replaced with reserves — should stay at 0 |
| **I/O errors** | read/write errors recorded by the disk |

Then, the **partitions** with free space and a usage bar, and the **S.M.A.R.T. self-test**.

### Self-test

- **Short test** — a few minutes; checks electronics and parts of the disk.
- **Long test** — scans the entire surface; can take **hours** on an HDD.
- **Abort** — stops the test in progress.

The card shows progress (updates every 4 seconds) and the **history** of the last tests, with the operating hours they ran on.

## What the numbers mean

- **S.M.A.R.T.** is a self-diagnosis system that all modern disks have. The disk tells the system what went wrong.
- **Reallocated sectors** above zero is a sign of degrading surface. A small stable value is not panic; rising fast, it is.
- **Power-on hours** is the disk's "odometer". An HDD with 34,000 h has nearly 4 years of effective operation.
- **Power cycles** counts startups — more relevant on laptops.

> **In plain language:** the self-test is like taking the car to inspection. The app orders the disk to do the test and watches the result; the disk does the work.

## What you can do

- See the status of each disk and each partition.
- Launch a short or long test and follow progress.
- Abort a test that's taking too long.

On the command line:

```bash
LinuxExplode --cli discos
LinuxExplode --cli autoteste                    # status and history
LinuxExplode --cli autoteste curto nvme0n1      # launch a short test
LinuxExplode --cli autoteste parar nvme0n1      # abort
```

## What you need

`smartctl` (package **smartmontools**) and permission to run it without password. The exact command is shown by the app itself when missing — see [Install](Install).

## Honest limits

- Inside Flatpak access to `/dev` is limited; the app says so on the page instead of inventing a verdict.
- A USB disk may not expose S.M.A.R.T. this way.
- The long test on an HDD slows the disk while running. You can abort it.
- The app **does not** test the whole disk on stress: stress uses a temporary file, deleted at the end.
