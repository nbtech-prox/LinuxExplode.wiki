# Network

![Network page](https://raw.githubusercontent.com/nbtech-prox/LinuxExplode/main/docs/wiki/pagina-rede.png)

Two different things, in the same place:

1. **Network diagnosis** — "is the internet good?" (quick test, ~15 seconds).
2. **Real throughput** — "how many MB/s does my local network do?" (between two computers).

## Network diagnosis

Press **Test network** and the app measures:

| Measure | What it means |
|---------|---------------|
| **Latency** (router and internet) | round-trip time of a packet, in ms — lower is better |
| **Jitter** | how much latency varies; high = unstable calls and games |
| **Packet loss** | percentage of packets that didn't arrive — should be 0 % |
| **DNS** | time to translate a name (`example.pt`) into an address |
| **Download / upload** | speed in Mbps, measured with Cloudflare servers |

> **In plain language:** latency is the time the ball takes to go and come back; speed is how much water passes through the hose. For gaming, latency matters more than speed.

## Real throughput — client/server

Measures throughput **between two of your PCs**, without going through third-party servers. One side listens, the other sends N MB and receives the same N MB back:

```
PC A: linux-explode --cli netbench servidor
PC B: linux-explode --cli netbench cliente 192.168.1.10 --mb 64
```

In the window: choose **Client** or **Server**, the other PC's IP, port (47820 by default) and test size.

The result shows **upload**, **download**, **average/min/max latency** and **jitter**. The protocol is minimal — 20 round trips of 8 bytes for latency, then bytes — and it's the same code on both sides, so the test proves the whole path.

> **In plain language:** it's like filling a bucket on PC A with water from PC B and pouring it back. It tells you if the problem is Wi-Fi, cable or ISP.

## What you can do

- Test internet in seconds, with numbers instead of "seems slow".
- Measure local network between two PCs (cable vs Wi-Fi, for example).
- Compare results over the day.

## Honest limits

- The quick test uses Cloudflare servers: measures the internet **to them**, not to a specific site.
- Real throughput depends on both sides: a slow PC or slow disk lowers the number.
- On loopback (same PC) values are kernel memory — they prove it works, not measure the network.
- Without network, the page opens with failed targets — and says so.
