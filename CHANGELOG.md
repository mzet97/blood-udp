# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[SemVer](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-29

### Added
- `recv_one`: one non-blocking receive classified as `Got`, `Pending` or `TooLarge`, with the
  kernel's `EMSGSIZE` turned into a value; `Packet` with sender, length and buffer offset.
- `recv_all`: drains a socket up to 256 datagrams per call and reports how many were dropped.
- `Reactor`: watches sockets by token, arms timers by slot on the monotonic clock, and waits
  on both with one `Poll`, never past the next deadline.
- Live tests on loopback sockets that wait on readability instead of sleeping: drain order and
  offsets, oversized datagrams, reactor events for sockets and timers, multicast join.
- Compiled platform probes under `examples/probes/` (bytes, clock, UDP semantics,
  non-blocking poll, multicast, port reuse).

### Known limitations
- Blood 0.0.26 exposes no `SO_REUSEADDR` for UDP sockets, so two sockets of one host cannot
  share a port; multicast discovery next to another DDS implementation on the same machine
  is not possible with this std.
- No in-memory transport yet.

[0.1.0]: https://github.com/mzet97/blood-udp/releases/tag/v0.1.0
