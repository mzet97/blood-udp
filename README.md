# blood_udp

UDP/IPv4 datagram transport for [Blood](https://github.com/anomalyco/blood): a receive that
says what happened, a drain that keeps packet offsets, and a reactor that waits on sockets and
timers with one `Poll` — pure Blood, `std` only, no C code, no FFI. Sending and binding are
`std.sys.Net` calls; this package adds what the std leaves to the caller.

## Status

The live transport is implemented and tested on real loopback sockets, and so is the
simulated one: an in-memory network with scripted faults and a virtual clock (14 tests: six on
real sockets, none of them sleeping, eight on the simulated network, two seeded in total).
Pre-alpha: the API can change until 1.0. See [CHANGELOG.md](CHANGELOG.md).

## Install

```sh
blood pkg add github:mzet97/blood-udp@v0.2.0 --name blood_udp --caps .Net,.Clock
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

## The simulated network

`Network` is a datagram network in memory for protocol code that is written as transitions:
endpoints are numbers, time is a counter that moves only when a test moves it, and every fault
is scripted, so a scenario is deterministic. No socket and no clock are touched; the
simulated network needs no capability grant (the package as a whole still does, because of the
live transport).

```blood
let n = blood_udp.Network.new(0)          // the virtual clock starts at 0 ns
let a = n.open()                          // endpoints are numbered from 1
let b = n.open()
n.set_capacity(b, 4)                      // at most 4 datagrams wait in b (0 = any)

n.lose_next()                             // the next datagram is lost
n.send(a, b, [1, 2, 3])
n.hold_next(5_000_000_000)                // the next one is held until t = 5 s …
n.send(a, b, [4])
n.send(a, b, [5])                         // … so this one passes it
n.advance_to(1_000_000_000)               // deliver what is due by t = 1 s
match n.poll(b) { .Some(bytes) => inspect(bytes), .None => () }   // [5]
n.link_down(a, b)                         // a cut link, both ways, until link_up()
n.stats.delivered                         // sent, delivered, lost, duplicated, overflowed, unreachable
```

- `send` applies the plan to exactly one datagram and clears it: `lose_next`,
  `duplicate_next`, `delay_next(ns)`, `hold_next(until_ns)`, `lose_next_with(percent, tape)`
  for a seeded loss rate.
- `advance_to(t)` never moves the clock backwards and delivers in (due, sequence) order; a
  destination whose queue is full loses the datagram (`overflowed`), as a full socket buffer
  would; an endpoint that does not exist is `unreachable` and is not counted as sent.
- `poll` takes the oldest datagram of an endpoint; `pending` and `on_wire` say how much is
  waiting.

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
  sends larger messages must fragment them itself. The limit is the interface's, not the
  address's: `examples/probes/burst.blood` (`BLOOD_PROBE_ADDR=<address>`) sends datagrams of
  1472 to 65000 octets — alone, three back to back, three read 200 ms late — and on
  `10.255.255.254`, delivered on `lo` (MTU 65536), every size crosses five times out of five,
  while on `127.0.0.1` nothing above 1472 does.
- Datagrams from two different sockets may arrive in any order relative to each other; the
  order within one socket is kept.
- **Consumers must grant host capabilities.** This package uses `std.sys.Net`, `std.sys.Poll`
  and `std.sys.Clock`, so a dependent declares
  `Dep { name: "blood_udp", source: …, caps: [.Net, .Clock] }` and then runs `blood pkg lock`:
  the grant is recorded in `package.lock`, and `blood check` refuses the dependency until it is.

## Not yet

- IPv6.
- Random delay and reordering as a rate (today they are scripted per datagram or chosen by
  the test with `std.Tape`).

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
BloodDDS project: bytes and clock, UDP semantics, non-blocking poll, multicast, port reuse, the largest datagram that crosses
the loopback, and the burst of large datagrams on one address (`burst.blood`, `BLOOD_PROBE_ADDR`).

## License

MIT — see [LICENSE](LICENSE).
