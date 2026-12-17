# libtorrent: recovering from a 548-byte µTP ceiling

**Why did restarting a torrent client cut CPU time per uploaded GB by a third?**
On a gigabit seedbox, we traced a shared packet-size limit that left new µTP
connections unable to probe above 548 bytes. This experimental fork gives
one connection at a time a chance to discover a larger path MTU.

[Read the patch and regression test](https://github.com/angristan/libtorrent-utp-recovery/commit/56b6244a2ce7c34382bf23b552288e556464a60c) · [Upstream base](https://github.com/arvidn/libtorrent/tree/29f4901b1be2de886b7f6fc6c64f99d22d6603f3) · [License](LICENSE)

## What we measured on stock libtorrent

qBittorrent 5.3.1, libtorrent 2.1.3, Linux, Intel N100, WireGuard (MTU 1420),
14 seeded torrents. Two five-minute windows on the same host:

| Metric | Before restart | After restart |
| --- | ---: | ---: |
| Connections (average) | 159 | 159 |
| Upload | 84.3 MB/s | 109.1 MB/s |
| Outgoing packets/s on the NIC | 154,259 | 85,154 |
| Host CPU busy | 80.5% | 69.3% |
| Host CPU-seconds per uploaded GB | 38.2 | 25.4 |

**These are restart measurements, not a benchmark of the patch.** CPU cost
fell 34%, but the peer mix and TCP/µTP split changed too. CPU cost is busy
core-seconds divided by decimal GB uploaded, not just the client process.

## How we found it

- In a million-packet sample before WireGuard encryption, 87.6% of outgoing
  IPv4 µTP data packets had exactly 548 bytes of UDP payload (576 minus
  20 IPv4 and 8 UDP header bytes). That includes the µTP header.
- Linux uprobes captured 98 calls to `mtu_for_dest()`. All three saved
  limits were 548 on every call. All 98 returned 548, even though the
  initial budgets were 1,472 or 1,452 bytes.
- After restarting, mean payload rose to about 1,387 bytes, then fell to
  1,234 bytes by minute ten. We missed the first six seconds of the trace.
  Of 42 subsequent writes, 15 lowered the shared limit, 5 raised it and
  22 left it unchanged. The limit affects **new** connections, so existing
  ones can still send larger packets.

The [original fallback](https://github.com/arvidn/libtorrent/pull/532)
protects paths that silently drop oversized packets. The socket manager
takes the maximum of three recent restrictions. Once all three reach the
floor, new connections cannot independently discover a better path.
We don't know why each individual probe failed.

## What changes

After ten minutes of restricted starts, the next eligible connection
gets its normal discovery range. Others stay capped. An acknowledged
probe above the shared limit can raise it to the size that worked.
Failures can still lower the limit. No fixed MTU, periodic restart or
change to WireGuard is required.

The limit is still shared: success on one path does not guarantee success
on another. A retry can also land on a peer that sends or requests little
data. The interval is experimental.

## Validation

The stock manager stayed at 548 after 11 simulated minutes. All three
`test_utp` cases passed with the patch on the upstream base and on 2.1.3,
including a loopback transfer. The regression injects limits and probe
acknowledgements; it does not simulate a real VPN black hole.

In the first 14 minutes of a live trial, sampled mean IPv4 µTP payloads
were 1,389 → 1,305 → 1,275 → 1,284 bytes. A restart alone also restores
large packets. The open question is whether recovery lasts under churn.

For the original project and build instructions, see
[libtorrent](https://github.com/arvidn/libtorrent) and its
[documentation](https://libtorrent.org/).
