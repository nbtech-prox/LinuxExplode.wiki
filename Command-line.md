# Command line

The application has a windowless mode, useful for scripts, servers and for those who like the terminal.

## Two ways to call it

Installed via Flatpak — the normal case — the executable is not on the `PATH`, so the full command is:

```bash
flatpak run pt.linuxexplode.LinuxExplode --cli info
```

To be able to write just `LinuxExplode`, create a shortcut (the `~/.local/bin` folder is already on the `PATH` on almost all distributions):

```bash
mkdir -p ~/.local/bin
printf '#!/bin/sh\nexec flatpak run pt.linuxexplode.LinuxExplode "$@"\n' > ~/.local/bin/LinuxExplode
chmod +x ~/.local/bin/LinuxExplode
```

Or prefer an `alias` in your shell:

```bash
echo "alias LinuxExplode='flatpak run pt.linuxexplode.LinuxExplode'" >> ~/.zshrc
```

The examples on this page use the short form `LinuxExplode`. If you didn't create the shortcut, replace `LinuxExplode` with `flatpak run pt.linuxexplode.LinuxExplode` on any line.

## View system

```bash
LinuxExplode --cli info          # system summary
LinuxExplode --cli freq          # frequency per core/thread and GPU clocks
LinuxExplode --cli sensores      # all hwmon sensors
LinuxExplode --cli potencia      # consumption: CPU (RAPL) + GPUs, total measured
LinuxExplode --cli discos        # disks, partitions and S.M.A.R.T.
LinuxExplode --cli placa         # PCIe links + chipset/memory/network temperatures
LinuxExplode --cli usb           # USB devices, speed and drivers
LinuxExplode --cli audio         # sound cards, PCM streams and PipeWire xruns
LinuxExplode --cli alertas       # warning rules, like the Alerts card
```

## Measure

```bash
LinuxExplode --cli bench multi ram disk        # CPU + RAM + disk
LinuxExplode --cli bench multi --repeticoes 3   # 3 runs: median and variation
LinuxExplode --cli bench single                 # one thread
LinuxExplode --cli bench gpu                    # Vulkan path tracer (dedicated GPU)
LinuxExplode --cli bench gpu 1                  # choose GPU by index
LinuxExplode --cli bench rt                     # hardware ray tracing
LinuxExplode --cli bench real                   # decompress + compile
LinuxExplode --cli bench latmem                 # memory latency from 4 KB to 256 MB
LinuxExplode --cli ranking                      # median of last 3, per target
```

## Record and save

```bash
LinuxExplode --cli gravar 60                    # records a 60 s session in CSV
LinuxExplode --cli fps [ficheiro]               # MangoHud session
LinuxExplode --cli relatorio html               # full report in home
LinuxExplode --cli relatorio json               # same, in JSON
```

## Stress and diagnosis

```bash
LinuxExplode --cli stress cpu 60
LinuxExplode --cli stress ram 60
LinuxExplode --cli stress disco 120
LinuxExplode --cli stress gpu 60
LinuxExplode --cli stress tudo 300
LinuxExplode --cli ciclos cpu 60 --ciclos 5 --pausa 30
LinuxExplode --cli vram --limite 2048 --bloco 128
LinuxExplode --cli autoteste curto nvme0n1
LinuxExplode --cli autoteste parar nvme0n1
LinuxExplode --cli suspender
LinuxExplode --cli suspender testar --segundos 15
LinuxExplode --cli netbench servidor
LinuxExplode --cli netbench cliente 192.168.1.10 --mb 64
LinuxExplode --cli historico                   # results history
LinuxExplode --cli historico --desde 2026-10-01 --ate 2026-10-31
```

## JSON output

All commands accept **`--json`** (or `-j`). The response is always an envelope with the same fields — no loose text on `stdout`:

```json
{
  "aplicacao": "LINUX EXPLODE",
  "versao": "0.20.16",
  "comando": "potencia",
  "quando": "2026-11-01T10:50:32+00:00",
  "dados": {
    "PacoteW": 20.96,
    "TotalW": 29.96,
    "TemRapl": true
  }
}
```

Examples with `jq`:

```bash
LinuxExplode --cli potencia --json | jq .dados.TotalW
LinuxExplode --cli bench multi --json | jq .dados.resultado.Score
LinuxExplode --cli sensores --json | jq '[.dados[] | select(.Tipo=="Temperatura")] | length'
LinuxExplode --cli placa --json | jq '.dados.reduzidos'
LinuxExplode --cli audio --json | jq '.dados.Xruns'
LinuxExplode --cli stress cpu 60 --json > ~/stress.json
```

> **In plain language:** `--json` is for other programs to read. If you just want to see, use the command without `--json` — the text is already in Portuguese.

## Notes

- The `--cli` exits before opening the window, so it works on headless servers.
- The `--cli` text is always in Portuguese, even if the window is in another language.
- The same data appears in the interface: the CLI doesn't invent or hide anything.
