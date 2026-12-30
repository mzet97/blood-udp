# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[SemVer](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `examples/probes/burst.blood`: datagrams of 1472 to 65000 octets - alone, three back to back,
  three read 200 ms late - sent from one address to another on the host (`BLOOD_PROBE_ADDR`),
  and what crossed. On `10.255.255.254` (`lo`, MTU 65536) every size crosses; on `127.0.0.1`
  (`loopback0`, MTU 1500) nothing above 1472 does. The library is unchanged.

## [0.2.0] - 2026-12-30

### Added
- `Network`: a simulated datagram network in memory with a virtual clock and scripted faults.
  Endpoints are opened with `open` and numbered from 1; `send`/`advance_to`/`poll`; per-datagram
  plans `lose_next`, `duplicate_next`, `delay_next`, `hold_next` and `lose_next_with` (seeded);
  `link_down`/`link_up` for a cut link; `set_capacity` for a bounded inbox; `Stats` with sent,
  delivered, lost, duplicated, overflowed and unreachable; `pending` and `on_wire`.
- Eight tests of the simulated network: delivery in time order and per endpoint, the clock
  never going backwards, reordering by hold and by delay, a lost datagram, a duplicated one, a
  cut link and its restoration, saturation of a bounded inbox, an unreachable endpoint, and a
  seeded run with about a third of the datagrams lost in which what survives arrives whole,
  once, in order per sender, and every datagram is accounted for.

[0.2.0]: https://github.com/mzet97/blood-udp/releases/tag/v0.2.0
[0.1.0]: https://github.com/mzet97/blood-udp/releases/tag/v0.1.0

### Added
- `recv_one`: one non-blocking receive classified as `Got`, `Pending` or `TooLarge`, with the
  kernel's `EMSGSIZE` turned into a value; `Packet` with sender, length and buffer offset.
- `recv_all`: drains a socket up to 256 datagrams per call and reports how many were dropped.
- `Reactor`: watches sockets by token, arms timers by slot on the monotonic clock, and waits
  on both with one `Poll`, never past the next deadline.
- Live tests on loopback sockets that wait on readability instead of sleeping: drain order and
  offsets, oversized datagrams, reactor events for sockets and timers, multicast join.
- A seeded test: random datagram sizes and two alternating senders, every datagram arriving
  whole, once, from its sender and in order within that sender.
- Compiled platform probes under `examples/probes/` (bytes, clock, UDP semantics,
  non-blocking poll, multicast, port reuse, largest datagram across the loopback).

### Known limitations
- Blood 0.0.26 exposes no `SO_REUSEADDR` for UDP sockets, so two sockets of one host cannot
  share a port; multicast discovery next to another DDS implementation on the same machine
  is not possible with this std.
- A datagram above 1472 octets is dropped silently by this host's loopback (MTU 1500 without
  fragmentation); `probe_mtu` measures the limit on any host. Nothing here fragments.
- No in-memory transport yet.

[0.1.0]: https://github.com/mzet97/blood-udp/releases/tag/v0.1.0
