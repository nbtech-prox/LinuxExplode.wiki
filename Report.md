# Report

![Report page](https://raw.githubusercontent.com/nbtech-prox/LinuxExplode/main/docs/wiki/pagina-relatorio.png)

Brings everything the application measured into a **single file** you can save, archive or send to someone.

## Generate full HTML

Press **Generate full HTML** and you get a standalone file:

- CSS and graphs **embedded SVG**;
- **zero network requests** and **zero JavaScript** — opens in any browser, even without internet;
- can be sent by email or saved on a pen drive.

What goes inside:

| Section | Content |
|---------|---------|
| **Highlights** | CPU, memory, GPU, disks, history runs and last stress |
| **System** | distribution, kernel, architecture, machine, motherboard, BIOS, uptime, CPU and RAM |
| **Graphics cards** | model, PCI, driver, clock, VRAM, temperature |
| **Disks and health** | model, size, S.M.A.R.T. verdict, hours, wear, self-test and partitions |
| **Sensors** | all hwmon readings, grouped by chip |
| **Benchmarks** | local ranking (median, best, last, variation) and last 15 runs |
| **Stress, cycles and VRAM** | last result of each, with aggregated metrics |
| **Recorded session** | summary of last CSV session and four graphs (CPU, GPU, power, frequency) |

## Generate JSON

For automation or to process data in another program. The same report, in structured text.

## Where files are saved

By default, in your home (`~/linux-explode-<date>.html`). The **Open** and **Open folder** buttons take you to the file.

The last result of each test is saved automatically in `~/.local/share/linux-explode/` (`ultimo-stress.json`, `ultimo-ciclos.json`, `ultimo-vram.json`), so the report doesn't depend on you having clicked "Save".

## Command line

```bash
LinuxExplode --cli relatorio html                  # saves to home
LinuxExplode --cli relatorio html /path/report.html
LinuxExplode --cli relatorio json                  # for automation
```

## What it's for, in practice

- **Asking for help** on a forum: a file with everything they'll ask you.
- **Saving state** before and after a cleaning, changing thermal paste or overclocking.
- **Comparing machines**: the same report from two PCs.
- **Archiving** a measurement you want to show later.

> **In plain language:** it's your PC's "exam sheet", in a single file that opens anywhere — without internet and without installing anything.

## Honest limits

- The report shows **what was measured**: without benchmarks or without stress, those sections say so instead of appearing empty.
- The report text is in Portuguese (the interface is what changes language).
- It doesn't include data from other programs — only what LINUX EXPLODE read and measured.
