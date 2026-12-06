# Devices

![Devices page](https://raw.githubusercontent.com/nbtech-prox/LinuxExplode/main/docs/wiki/pagina-dispositivos.png)

Answers three questions that before only the terminal could answer: **is this card's link at maximum?**, **at what speed did this peripheral connect?** and **is audio failing?** Everything read from the kernel, without root and without `lspci`/`lsusb`.

## PCI Express

One line per device, with:

| Column | What it is |
|--------|------------|
| **Address** | `03:00.0` — the card's "address" on the bus |
| **Link in use** | generation and width negotiated now (`PCIe 4.0 x16`) |
| **Class** | what type of device it is (graphics card, audio, storage, network…) |
| **Name** | manufacturer and model |
| **Useful bandwidth** | how many GB/s that gives in practice (`≈ 31.5 GB/s`) |

The **Show bridges** box reveals the "switches" that connect several devices. Hidden by default: on a bridge the value in use is the link it serves, not a capacity — comparing it with the maximum would give false warnings.

> **In plain language:** PCI Express is the highway between the graphics card and the processor. The "link in use" column says how many lanes are open and at what speed; if it says `x8` instead of `x16`, the card is using half the lanes (slot, riser or power saving).

## USB

Each connected device, with manufacturer, product, ID, version, **negotiated speed** (1.5 Mbps, 12, 480 Mbps, 5, 10 or 20 Gbps), interface classes, driver and the power it requests.

Speed is what the kernel reports — **it is not a throughput test**, and the card says so. Devices without text descriptors don't appear as "Unknown": the name is deduced from the driver (a dongle with `btusb` appears as *Bluetooth Adapter*).

## Audio

- **Cards** — index, name, driver and bus.
- **PCM streams** — what is playing or recording, with rate, channels, format, **period** and **buffer** in milliseconds.
- **Xruns** — audio failures counted by the PipeWire server (column `ERR` of `pw-top`). It's an accumulated counter since the node started; returns to zero when the server restarts.
- **Quantum** — the PipeWire processing block size (1024 frames at 48 kHz = 21.3 ms).

> **In plain language:** if you hear crackles in the sound, check **xruns**. If they rise while playing music, the system isn't able to feed the card in time. The app distinguishes "no xruns" from "couldn't ask" — the second appears written, not as zero.

## What you can do

- Confirm if a graphics card is using all slot lanes.
- Find out at what speed a USB disk or pen connected.
- Check if audio is failing and with what latency.

```bash
LinuxExplode --cli placa
LinuxExplode --cli usb
LinuxExplode --cli audio
```

## Honest limits

- Bandwidth is **theoretical**: it's the link bandwidth, not a real transfer measurement.
- The maximum is what the device itself announces, not the slot's.
- Without PipeWire (or inside a sandbox without socket), xruns appear as "not measured".
- USB devices that don't expose S.M.A.R.T. don't show health.
