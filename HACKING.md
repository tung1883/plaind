# Developing plaind

## Build

```
cargo build --release
```

Needs a C toolchain for the native deps (PTY, screen capture, input). On Windows
either MSVC Build Tools or the GNU toolchain
(`cargo +stable-x86_64-pc-windows-gnu build`).

Screen capture and input injection are the default features `screen` and
`input`; a headless box can drop them:

```
cargo build --release --no-default-features
```

## Layout

| file | role |
|---|---|
| `src/proto.rs` | framing + MessagePack helpers |
| `src/pairing.rs` | token store, `pair` subcommand |
| `src/session.rs` | one connection: handshake + frame loop |
| `src/pty.rs` | the `pty` channel (a real shell) |
| `src/screen.rs` | the `screen` channel (JPEG frames) |
| `src/input.rs` | the `input` channel (mouse + keyboard) |
| `src/desktop.rs` | routes `screen` / `input` to this process or to the desktop agent |
| `src/service.rs` | Windows: the SYSTEM service (`plaind service …`) |
| `src/agent.rs` | Windows: the desktop agent the service runs |
| `src/windesk.rs` | Windows: session, token and desktop helpers |
| `src/procs.rs` | the `proc` channel (`sysinfo`) |
| `tests/smoke.rs` | end-to-end handshake + shell round-trip |

See [PROTOCOL.md](PROTOCOL.md). Bump `PROTO` on any breaking change: the phone rejects a mismatched major during the handshake.
