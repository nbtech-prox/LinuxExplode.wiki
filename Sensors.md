# Sensors

![Sensors page](https://raw.githubusercontent.com/nbtech-prox/LinuxExplode/main/docs/wiki/pagina-sensores.png)

The everyday page: **is it hot? Are the fans working? How much does it consume? Is it losing performance?**

## What you see

### Alerts

A card at the top says if something is outside limits and lets you change them:

| Rule | Triggers when | Source limit |
|------|---------------|--------------|
| CPU hot | processor temperature ≥ limit | 90 °C |
| GPU hot | graphics card temperature ≥ limit | 90 °C |
| Fans at zero | all fans at 0 RPM with CPU at ≥ 65 °C | — |
| Low space | a partition with less than X GB free | 10 GB |

The **System notifications** box sends an alert to your environment (at most one per rule every 15 minutes). Inside Flatpak `notify-send` normally doesn't exist and the app disables the option — instead of failing silently.

### Live

Four graphs of the last **60 seconds**, one sample per second: CPU temperature, GPU temperature, power and average frequency. The temperature line turns red starting at 90 °C.

### Throttling

Compares effective frequency with processor maximum and counts **frequency drop episodes** (frequency 15 % below maximum with processor busy). On AMD the firmware does not publish throttle counters and the card says so — instead of showing an invented number.

### Energy and cost

Shows energy spent **in this session**, average in watts, and a cost projection per day and per month. Enter your tariff (€/kWh) and the account adjusts. The average includes time with the window open, even with the PC idle — it's stated on the card.

You need to run `sudo ./permitir-energia.sh` once (see [Install](Install)) for the app to be able to read the CPU counters.

### Recorded session

Records CPU, GPU, power and frequency **once per second** into a CSV file. At the end it shows the summary (average, min, max) and four graphs of the whole session. Writing is incremental: closing the app in the middle doesn't lose what was already measured.

### Sensor list

Below, all sensors exposed by the kernel, grouped by chip:

- `CPU (k10temp)` — AMD; `CPU (coretemp)` — Intel
- `GPU (amdgpu)` / `GPU (Intel)` / `GPU (NVIDIA)`
- `Motherboard (NCT6687D)`, `Motherboard (IT87)`… — motherboard fans and voltages
- `nvme`, `Chassis (ACPI)`, etc.

The filters at the top (**All**, **Temperature**, **Fan**, **Power**, **Voltage**, **Frequency**) change what appears. In the **Frequency** filter, CPU cores come first and GPU after; in the **Power** filter, the *PC Consumption* card appears before the list.

## What the numbers mean

- **°C** — degrees Celsius. Below 60 °C is comfortable; 80–90 °C is effort; above the app limit, it's an alarm signal.
- **RPM** — fan rotations per minute. Zero with the machine hot can mean passive curve (normal on some boards) or fan turned off.
- **W** — watts. The power card measures the **CPU socket + GPUs**, not the wall socket: missing motherboard, disks and power supply losses.
- **V** — motherboard voltages (12 V, 5 V, 3.3 V and processor internals).

> **In plain language:** if numbers are green and fans are spinning, everything is fine. If an alert appears, the card says which rule triggered and at what temperature.

## What you can do

- Change alert limits and electricity tariff.
- Record a session and view it later.
- Filter by sensor type.
- See the same in text: `LinuxExplode --cli sensores` or `--cli potencia`.

## Honest limits

- Only sensors known to the kernel appear. On a virtual machine there are almost none.
- GPU usage (%) and VRAM only exist on AMD (`amdgpu`); on NVIDIA and Intel there is name and temperature.
- If the motherboard needs a kernel module that isn't loaded, its fans don't appear. The app doesn't load modules — it says what's missing.
