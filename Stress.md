# Stress

![Stress page](https://raw.githubusercontent.com/nbtech-prox/LinuxExplode/main/docs/wiki/pagina-stress.png)

Serves to answer **"can the machine handle it? Does it overheat? Is it stable?"** — by putting the computer to work seriously, with a thermal protection that cuts the test before it's too late.

> **Attention:** this is serious load. The machine heats up, fans make noise and the electricity bill goes up a bit. Not for running unattended.

## Configuration

You choose before starting:

| Field | Options |
|-------|---------|
| **Duration** | how long the test runs |
| **CPU threads** | all (16) or a number |
| **CPU load** | vector FMA (SIMD), integer, floating point, memory |
| **Memory to fill** | 25 %, 50 % or 75 % of RAM |
| **Thermal guard** | 85, 90, 95 or 100 °C |
| **Disk per pass** | 512 MB, 1 GB, 2 GB… |

## The tests

| Button | What it does | What it measures |
|--------|--------------|------------------|
| **Test CPU** | continuous calculation passes | millions/s, GFLOP/s, temperature, power |
| **Test RAM** | fills memory, writes a pattern, reads back and **verifies every word** | GB/s write and read, errors |
| **Test GPU** | Vulkan path tracer in a loop | millions of points/s, temperature and power |
| **Test disk** | writes and reads back verifying, sequential and 4 KB | MB/s, IOPS, different bytes |
| **All (burn-in)** | all four in parallel | everything, plus temperature peaks |

## Thermal guard

Reads CPU and GPU sensors **four times per second** and stops everything when a limit is passed. The result says which sensor triggered and at what temperature:

```
stopped — thermal guard: CPU at 96 °C (limit 95 °C)
```

Peaks are recorded even if the test is cut.

## Scheduled cycles

A long test says the machine can handle it; **N equal cycles say if it repeats the result**.

You choose the target, duration of each cycle, number of cycles and pause between them. At the end, the card shows per metric the **median, minimum, maximum and variation**. Variation is only stated from 3 cycles — with 2, it says "small sample". Above 3 %, it warns the machine did not repeat the result.

## GPU memory (VRAM)

Fills graphics card memory in blocks (64 MB to 1 GB), **writes a pattern into each full block** and reads back samples to compare. When the driver refuses a block, the test ends and says the response (`ErrorOutOfDeviceMemory`). Usage in `/sys` serves as independent proof.

> Filling until the driver refuses can leave the desktop without memory. With the desktop running, 2 GB is a safe limit on these cards.

## Record and report

The **Log** card keeps the last 12 entries (start, end, stops). **Save report** writes a JSON to `~/linux-explode-relatorios/stress-<date>.json` with configuration, results, peaks and measured energy.

## Command line

```bash
LinuxExplode --cli stress cpu 60                 # 1 minute, all cores
LinuxExplode --cli stress ram 60
LinuxExplode --cli stress disco 120
LinuxExplode --cli stress tudo 300               # 5-minute burn-in
LinuxExplode --cli stress cpu 30 --limite 80     # tighter thermal guard
LinuxExplode --cli ciclos cpu 60 --ciclos 5 --pausa 30
LinuxExplode --cli vram --limite 2048 --bloco 128
```

## Security

- The disk test file is created in `~/.cache/linux-explode/stress/` and **deleted at the end**.
- RAM always leaves 1 GB free; without enough memory, the test refuses to start instead of causing the OOM killer.
- Leaving the page stops the test.
- No writing to system disks or changing settings — it's just load.

## Honest limits

- GPU stress uses the project's renderer; doesn't replace dedicated tools.
- Disk stress runs on a file inside your home — doesn't test the whole disk.
- CPU load is synthetic: heats and measures, but doesn't predict a specific game's performance.
