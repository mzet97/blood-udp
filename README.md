# blood_udp

UDP/IPv4 datagram transport for [Blood](https://github.com/anomalyco/blood): a small socket
wrapper over `std.sys.Net`, a readiness loop over `std.sys.Poll`, multicast helpers with
runtime capability detection, and a deterministic in-memory transport for tests — all pure
Blood, `std` only, no C code, no FFI.

## Status

Pre-alpha, under construction. The package currently holds the scaffold; the live transport
lands with the first tagged release together with compiled platform probes (bind, send,
receive, non-blocking mode, poll with timeout, multicast join). Until then the API will change
without notice. See [CHANGELOG.md](CHANGELOG.md).

## Install

```sh
blood pkg add github:mzet97/blood-udp@v0.1.0 --name blood_udp
blood pkg lock
```

`--name blood_udp` is needed because the repository name uses a dash and the package name an
underscore.

## Scope

- Live transport: bind, `send_to`, `recv_from` with truncation detection, non-blocking mode,
  `Poll.wait` with a timeout, quiet close, local port lookup.
- Multicast: IPv4 group join with capability detection (the std op may be a stub on some
  platform; the library reports what actually works).
- In-memory transport with programmable loss, duplication, delay, reordering and saturation,
  plus a virtual clock, so protocol code runs the same transitions in production and tests.

## Development

Requires Blood 0.0.26 (pinned in `workspace.blood`) and Clang 16+.

```sh
blood check
blood test
blood build blood_udp_examples.main -o /tmp/udp_example && /tmp/udp_example
```

## License

MIT — see [LICENSE](LICENSE).
