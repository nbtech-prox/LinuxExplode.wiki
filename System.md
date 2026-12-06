# System

![System page](https://raw.githubusercontent.com/nbtech-prox/LinuxExplode/main/docs/wiki/pagina-sistema.png)

Answers the question **"what computer is this?"**: operating system, processor, memory, motherboard, graphics cards, and a suspend/resume test.

## What you see

At the top, four large numbers:

| Number | What it is |
|--------|------------|
| **16 threads** (with "8 cores" below) | how many tasks the processor can run at the same time |
| **60.4 GB** RAM | installed memory, with the used part below |
| **3.89 GHz** | current frequency, with the maximum (turbo) below |
| **4 h 7 m** | how long the computer has been on |

Then, one card per topic:

- **Operating system** — distribution, kernel, architecture (x64), machine model.
- **Processor** — model, cores/threads, current and maximum frequency, L3 cache.
- **Memory** — installed, in use, available, swap and **each module**: capacity, generation (DDR5), speed (5200 MT/s), manufacturer, part number, manufacture date.
- **Motherboard and BIOS** — manufacturer, model, version and BIOS date.
- **Graphics card** — model, PCI address, driver and — on AMD — temperature, usage and VRAM.
- **Suspend and resume** — tests if the machine sleeps and wakes, and measures how long it slept.

## What the numbers mean

- **Threads vs cores** — the processor has 8 physical cores, but each handles 2 tasks at the same time (16 threads). It's like 8 employees with 2 phones each.
- **Frequency** — GHz is "billions of operations per second". The value goes up and down depending on load and temperature; the maximum is the turbo the manufacturer allows.
- **L3 cache** — very fast memory inside the processor, avoiding going to RAM.
- **Memory modules** — the app reads the SPD from the module itself (a small memory the module has), so it shows the manufacturer and date, not an estimate.

## What you can do

- **Update** data after connecting new hardware.
- **Test suspend/resume**: you can choose the duration and use **Simulate (without sleeping)** to see the clock count without the machine sleeping.
- See the history of the last suspension test.

## What the app does not do

- It does not change anything on the system: read-only.
- On a laptop or virtual machine, some fields appear as "—" — because the kernel does not expose them. In that case the app explains why instead of inventing.

> **In plain language:** this is your PC's "technical sheet". If you ever need to ask for help on a forum, this page has almost everything they will ask you.
