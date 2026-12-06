# Benchmark

![Benchmark page](https://raw.githubusercontent.com/nbtech-prox/LinuxExplode/main/docs/wiki/pagina-benchmark.png)

Measures **how fast** the computer is — and keeps results so you can compare over time.

## GPU score (Vulkan)

The first card runs the same "path tracer" (a 3D renderer that simulates light) on the graphics card, in Vulkan:

- Choose the GPU in the list (dedicated or integrated).
- **Test GPU** opens a pop-up that renders the scene **live**, with the camera orbiting, and measures at the same time.
- In the pop-up you choose the resolution, from **320×180 up to 4K**.
- **Test ray tracing** does the same with the hardware ray tracing units (requires `VK_KHR_ray_query`; if not present, the button responds "unavailable").

The score is **samples per second ÷ 1000**: goes up with the graphics card, not the processor. On this machine, an RX 6700 XT gives about **13 million**.

> **In plain language:** the graphics card draws the same image millions of times; the score says how many it managed. The higher, the better and faster the card.

## Game FPS (MangoHud)

The **FPS · MangoHud session** card reads the CSV files that MangoHud records when you play. Shows **average FPS**, **1 % low**, **0.1 % low** and **average frametime**, with a graph of frametimes.

- **1 % low** is the speed in the worst moments — what you feel as "stutters", even with high average.
- On Wayland no application sees another's frames; MangoHud is the honest way to measure.
- The app tells you how to configure MangoHud when it doesn't find sessions (see [Install](Install)).

## CPU score

The **CPU · Benchmark** card draws the same scene on the processor, always at 960×540 with 1024 samples per pixel:

- **Multi-core** uses one thread per core; **Single-core** uses just one.
- The score is **samples per second ÷ 10,000** — comparable between machines with the same version.

## Memory, disk and real tasks

- **RAM** — bandwidth (GB/s) and latency in ns, with a **latency curve by block size**: shows L1, L2, L3 and RAM. It's how to see if cache is working as it should.
- **Disk** — sequential write and read, 4K random and latency.
- **Real task** — decompress 48 MB (with SHA-256 verification of the result) and compile 1500 C functions. No network; if decompression result doesn't match, the number is discarded.

## Ranking and history

- **Local ranking** — for each target, the **median of the last 3 runs**, variation between them and the difference of the last from the median.
- Above **3 %** variation, the card warns the machine was not stable and the score is worth little. (It's different from "the test failed".)
- **Results history** — search by text, filter by period (7/30/90 days), list and graph; export to CSV or JSON and import from another machine.

```bash
LinuxExplode --cli bench multi ram disk    # CPU + RAM + disk
LinuxExplode --cli bench gpu                # Vulkan path tracer
LinuxExplode --cli bench rt                 # ray tracing
LinuxExplode --cli bench real               # decompress + compile
LinuxExplode --cli ranking                  # median of last 3, per target
```

## What the numbers mean

- **Score** — relative number: only makes sense compared to another run **of the same test** on the same version.
- **Variation** — how much the last runs differ from each other. Little variation = reliable result.
- **Median** — the middle value: less sensitive to an isolated spike than the average.

> **In plain language:** a number alone is not a result. The app always shows the median, the variation and how many runs were made — that's what makes the number usable.

## Honest limits

- Without Vulkan driver (virtual machine, server), the page says so and doesn't invent a score.
- Software devices (llvmpipe) are ignored: measuring GPU on CPU says nothing.
- The ray tracing score **is not comparable** with the compute score (the scene is larger).
- Runs with the machine busy give low values. Close what's running.
