# libtorrent: µTP path MTU recovery

Restarting qBittorrent cleared a 548-byte ceiling on new µTP connections.
**The patch gives libtorrent a way to recover without a restart.** Once
every ten minutes, one new connection can probe above the shared ceiling
without disconnecting other peers. Only an acknowledged larger probe can
raise the ceiling through this recovery mechanism.

CPU time per uploaded GB fell **34% after restarting qBittorrent with
stock libtorrent**. That comparison motivated the patch. It does not
measure the performance of this fork.

[Patch and regression test](https://github.com/angristan/libtorrent-utp-recovery/commit/56b6244a2ce7c34382bf23b552288e556464a60c) · [Upstream RC_2_1 base](https://github.com/arvidn/libtorrent/tree/29f4901b1be2de886b7f6fc6c64f99d22d6603f3) · [Original VPN workaround](https://github.com/arvidn/libtorrent/pull/532)

## Why 548 bytes?

In a capture of one million outgoing IPv4 µTP data packets, 87.6% had
exactly 548 bytes of UDP payload. All 98 traced calls to
`utp_socket_manager::mtu_for_dest()` returned 548.

Libtorrent starts with a conservative floor derived from a 576-byte IPv4
packet. The capture point was the tunnel interface, before WireGuard
encapsulation. With no IP options or µTP extensions:

```text
|<------------------- 576 B IPv4 packet ------------------->|
| IPv4 (20) | UDP (8) | uTP (20) | data (528)              |
                      |<------- 548 B UDP payload --------->|
```

The interface MTU was 1,420 bytes. The 548-byte value came from
[libtorrent's initial floor](include/libtorrent/aux_/utp_stream.hpp#L951),
not the tunnel configuration.

## Where discovery gets stuck

If a connection times out after repeated sends of a packet larger than
its known working floor, the [timeout handler](src/utp_stream.cpp#L3510-L3520)
records its current probe size. The [socket manager](include/libtorrent/aux_/utp_socket_manager.hpp#L109-L124)
keeps three values in a ring shared across destinations. Each starts at
65,536. The **maximum** of the three limits the initial search range for
new connections.

```text
                     Linux uprobes, stock libtorrent 2.1.3

  calls     budget              selection             result
     61       1472      min(1472, max(548, 548, 548))   548
     37       1452      min(1452, max(548, 548, 548))   548

  first probe = (floor + ceiling) / 2 = (548 + 548) / 2 = 548
```

A new connection can't discover a larger packet size when the search
interval has zero width. Older connections can still send larger packets.
The shared value can move in either direction while those connections
remain active.

## Why a restart helped

Restarting qBittorrent destroys the socket manager and disconnects every
peer. The new manager starts with three unrestricted entries. The patch
keeps the manager running and can replace a single entry instead.

```text
  Starting state                  [  548,   548,   548]  ceiling = 548 B
    |
    +-- stock: restart            [65536, 65536, 65536]  normal path budgets
    |
    +-- patched: no restart
          one retry allowed       [  548,   548,   548]  others still capped
          example: 1200 B ACKed   [ 1200,   548,   548]  ceiling = 1200 B
```

The ceiling limits discovery on **new** connections. Raising it does not
resize packets on existing connections.

## What the patch changes

```text
  new connection
        |
        v
  budget > shared limit? -- no --> use normal budget
        |
       yes
        |
  retry due? ------------- no --> use shared limit
        |
       yes
        |
        +--> rearm timer; use normal budget for this connection
                              |
                     per-path discovery
                       /              \
              larger probe ACKed      no ACK
                      |                  |
              record proven size      keep timeout fallback
```

The [first restricted lookup](src/utp_socket_manager.cpp#L94-L102) arms
the timer. The next eligible lookup after expiry consumes the retry.
Nothing runs periodically on an idle socket manager. The normal budget
is a ceiling, not the size of the first packet sent.

The [ACK path](src/utp_stream.cpp#L2190-L2197) also learns from existing
connections. A probe that raises the peer's floor and exceeds the shared
limit enters the ring. Smaller successful probes don't lower it. Three
subsequent failures can still bring it down.

## Restart benchmark: stock libtorrent on both sides

Intel N100, Linux, qBittorrent 5.3.1, libtorrent 2.1.3, WireGuard,
1 Gb/s Ethernet, 14 seeded torrents. Both five-minute windows below
used **unpatched** libtorrent.

| Metric | Before restart | After restart |
| --- | ---: | ---: |
| Mean connections | 159 | 159 |
| Upload | 84.3 MB/s | 109.1 MB/s |
| NIC transmit packets/s | 154,259 | 85,154 |
| Host CPU busy | 80.5% | 69.3% |
| Host CPU-seconds per uploaded GB | 38.2 | 25.4 |

CPU cost is busy core-seconds divided by decimal GB uploaded.
It fell 34% after a restart. The TCP/µTP split and peers changed too,
so this comparison cannot isolate the effect of packet size.

```text
  stock, after restart     mean UDP payload     shared ceiling
         +6 s                     1387 B             1391 B
         +1 min                   1380 B             1380 B
         +5 min                   1333 B             1336 B
        +10 min                   1234 B             1115 B
```

Tracing resumed six seconds after startup. Of 42 observed writes, 15
lowered the ceiling, 5 raised it and 22 left it unchanged. All 8,138
observed decisions matched the selection rule. The trace doesn't tell
us why each packet went unacknowledged.

## Validation and limits

The [regression test](test/test_utp.cpp#L150-L196) injects three 548-byte
restrictions and advances the manager clock. Stock stayed at 548 after
11 simulated minutes. The patched test checks a single retry, a failed
retry, recovery to 1,200 bytes, the IPv6 budget and renewed fallback.
All three `test_utp` cases passed on the patched upstream base and 2.1.3,
including a loopback transfer.

The test injects ACKs; it doesn't reproduce a VPN black hole. A packet
that works on one path may fail on another, and a quiet peer may consume
a retry without ever probing. Ten minutes is an experimental interval.

## Patched trial: early observations

The patched host's mean IPv4 µTP payload was 1,389 bytes at startup,
1,305 at two minutes, 1,275 at four and 1,284 at fourteen. Restarting
stock also restored large packets. **Sustained performance is still
under test.**

[Upstream libtorrent](https://github.com/arvidn/libtorrent) · [Documentation](https://libtorrent.org/) · [License](LICENSE)
