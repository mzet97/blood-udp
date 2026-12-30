# blood_udp

UDP/IPv4 datagram transport for [Blood](https://github.com/anomalyco/blood): a receive that
says what happened, a drain that keeps packet offsets, and a reactor that waits on sockets and
timers with one `Poll` — pure Blood, `std` only, no C code, no FFI. Sending and binding are
`std.sys.Net` calls; this package adds what the std leaves to the caller.

## Status

The live transport is implemented and tested on real loopback sockets (6 tests, none of them
sleeping: five on fixed scenarios, one seeded over random datagram sizes and senders). The
in-memory transport with programmable failures is planned. Pre-alpha: the API can change
until 1.0. See [CHANGELOG.md](CHANGELOG.md).

## Install

```sh
blood pkg add github:mzet97/blood-udp@v0.1.0 --name blood_udp
blood pkg lock
```

`--name blood_udp` is needed because the repository name uses a dash and the package name an
underscore.

## Quick start

```blood
let rx = std.sys.bind_udp(std.sys.SocketAddr.v4(ip, port))?
defer std.sys.Net.close_quiet(move rx)
std.sys.Net.set_nonblocking(rx, true)?

let reactor = blood_udp.Reactor.open()?
defer blood_udp.Reactor.close(mut reactor)
blood_udp.Reactor.watch(mut reactor, rx, 1)?
blood_udp.Reactor.set_timer(mut reactor, 0, .Some(std.sys.Clock.now() + 500_000_000))

let n = blood_udp.Reactor.wait(mut reactor, .None)?   // readable or due, whichever first
for i in 0..n {
    match blood_udp.Reactor.event(reactor, i) {
        .Readable { token } => {
            let buf = std.bytes.Bytes.with_capacity(65536)
            let packets: Vec<blood_udp.Packet> = []
            let dropped = blood_udp.recv_all(rx, mut buf, 65507, mut packets)?
            for p in packets {
                let bytes = buf.view_range(p.offset, p.offset + p.len)   // one datagram
                let sender = p.from
            }
        },
        .Timer { slot } => resend_announcement(),
    }
}
```

## What it does

- **`recv_one`** classifies one receive: `Got(Packet)`, `Pending` (nothing to read, or an
  interrupted call) or `TooLarge`. A datagram above the room the buffer offers is dropped by
  the kernel and nothing is written; `std.sys.Net.recv_from` reports that as `EMSGSIZE`, which
  this package turns into a value instead of an error.
- **`Packet`** carries the sender, the length and the offset at which the octets were appended
  in the buffer, so many datagrams can share one buffer.
- **`recv_all`** drains a socket until it would block, at most `RECV_BATCH` (256) datagrams at
  a time so a flood cannot starve timers, and returns how many were dropped.
- **`Reactor`** watches sockets by token and arms timers by slot, both on the monotonic clock.
  One `wait` blocks until a socket is readable, a timer is due or the given time passes, and
  never sleeps past the next deadline. Events come back as `Readable { token }` and
  `Timer { slot }`; a timer fires once.

## Platform notes (Blood 0.0.26, Linux)

- `std.sys.Poll.wait` appends to the event vector and returns its length without clearing it;
  the reactor clears it before every wait.
- Readiness is level-triggered: a socket stays readable while datagrams wait in it. Read them
  before relying on a timer-only wait.
- Neither `std.sys.bind_udp` nor `std.sys.Net.socket` + `std.sys.Net.bind` sets `SO_REUSEADDR`
  on a UDP socket, and the std exposes no option for it: a second bind on the same port fails
  with `EADDRINUSE`, even when the first holder set the flag. Sockets that must share a port
  on one host (multicast discovery next to another implementation) cannot; use distinct ports.
- `std.sys.Net.join_multicast_v4` works on Linux, including on the loopback interface.
- A UDP datagram that does not fit one IP packet is dropped **silently** on this host's
  loopback: the send succeeds and nothing arrives. Measured with `examples/probes/mtu.blood`,
  1472 octets cross and 1473 do not (WSL2 in mirrored mode routes `127.0.0.1` through an
  interface with MTU 1500). Any network with MTU 1500 has the same limit, so a protocol that
  sends larger messages must fragment them itself.
- Datagrams from two different sockets may arrive in any order relative to each other; the
  order within one socket is kept.
- **Consumers must grant host capabilities.** This package uses `std.sys.Net`, `std.sys.Poll`
  and `std.sys.Clock`, so a dependent declares
  `Dep { name: "blood_udp", source: …, caps: [.Net, .Clock] }` and then runs `blood pkg lock`:
  the grant is recorded in `package.lock`, and `blood check` refuses the dependency until it is.

## Not yet

- An in-memory transport with programmable loss, duplication, delay, reordering and saturation,
  and a virtual clock, so protocol code runs the same transitions in production and tests.
- IPv6.

## Development

Requires Linux x86-64 (x86-64-v3), Blood 0.0.26 (pinned in `workspace.blood`) and Clang 16+.
The tests bind ephemeral loopback ports.

```sh
blood check
blood lint
blood test
blood test --seeds 0:64
blood build blood_udp_examples.main -o /tmp/udp_example && /tmp/udp_example
```

`examples/probes/` holds the compiled platform probes whose output is recorded in the
BloodDDS project: bytes and clock, UDP semantics, non-blocking poll, multicast, port reuse and
the largest datagram that crosses the loopback.

## License

MIT — see [LICENSE](LICENSE).
