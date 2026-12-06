# Glossary

Terms that appear in the application, explained without assuming technical knowledge.

## System and files

**Flatpak**
: Linux application packaging format. Brings the libraries it needs inside the package and runs in a "sandbox" (an isolated box), so it works the same on any distribution.

**Sandbox**
: Isolated box where the application runs. It only sees what's allowed — in this case, `/sys` and `/proc` read-only, its own data folder and the MangoHud folders.

**`/sys` and `/proc`**
: Two special Linux folders that don't exist on disk: the kernel shows hardware status there in real time. Almost everything the application shows comes from there.

**DMI / BIOS**
: Information the motherboard stores about itself: manufacturer, model, BIOS version.

**Root**
: The user with all powers ("administrator"). The application avoids needing it.

## Energy and temperature

**hwmon**
: The kernel system that exposes temperature, fan, voltage and power sensors.

**RAPL**
: Processor energy counters (`intel-rapl` on Linux, also on AMD). Give watts and accumulated energy from the CPU socket. The kernel hides them by default (`0400 root`) — hence the `permitir-energia.sh` script.

**Socket**
: The "socket" where the processor plugs into the motherboard. RAPL measures socket consumption, not the wall socket.

**Throttling**
: When the processor lowers frequency on purpose — due to temperature, consumption or manufacturer limit — to avoid damage. Performance is lost.

**Turbo**
: Frequency above nominal, used for short periods when there's temperature and power headroom.

## Disks

**SSD / HDD / NVMe**
: SSD stores in electronic memory (fast, no moving parts); HDD stores on magnetic platters (slower, with moving parts); NVMe is an SSD connected directly to the PCIe bus (the fastest).

**S.M.A.R.T.**
: Disk self-diagnosis. Counts bad sectors, operating hours, temperature and self-test results. Requires the `smartctl` program.

**Reallocated sector**
: A piece of the disk that went bad and was replaced by a reserve one. Zero is good; rising fast is end-of-life sign.

**Self-test**
: The disk testing itself. Short = minutes; long = hours, because it scans the entire surface.

## Graphics and performance

**Vulkan**
: The modern Linux API for graphics card access. The benchmark uses it to run the same renderer on the GPU.

**Path tracing**
: Rendering technique that simulates the path of light. Heavy on purpose — serves to measure.

**Ray tracing**
: Ray intersection calculation performed by dedicated card units (RT cores). More realistic and faster than doing the same on the processor.

**Samples per pixel (spp)**
: How many rays are launched per pixel. More samples = cleaner image and slower.

**FPS / 1 % low**
: Frames per second. **1 % low** is the speed in the worst 1 % of moments — what you feel as stuttering.

**MangoHud**
: Layer that draws information on top of games and records a CSV per session. The app reads those CSVs.

**GFLOP/s**
: Billions of floating-point operations per second. Measure of raw computation.

**Median**
: The middle value of an ordered list. Less sensitive to spikes than the average — that's why the app uses it to compare runs.

**Variation**
: How much the last runs differ from each other. Little variation = reliable result.

## Network

**Latency**
: Round-trip time of a packet, in milliseconds. For gaming and calls, it matters more than speed.

**Jitter**
: How much latency oscillates. High jitter = choppy sound and unstable games.

**Packet loss**
: Percentage of packets that didn't arrive. Should be 0 %.

**Mbps / MB/s**
: Megabits per second (networks) vs megabytes per second (files). 1 MB/s ≈ 8 Mbps.

## Audio

**PipeWire**
: The modern Linux audio server. Manages sound streams and counts failures.

**Xrun**
: An audio failure: the server didn't deliver data in time and you hear a pop.

**Quantum**
: The PipeWire processing block size. Small blocks = less latency, more xrun risk.

## Security and distribution

**GPG**
: Digital signature system. The Flatpak repository is signed: your system refuses an update with an invalid signature.

**SHA-256**
: File digital fingerprint. If one byte changes, the value changes — serves to confirm the download wasn't corrupted.
