<h1>
<p align="center">
  <img src="assets/plaind-128.png" alt="plaind logo" width="128">
  <br>plaind
</h1>
  <p align="center">
    The computer side of Plain's developer tools.
    <br />
    A shell, a screen mirror and a process list for your phone.
    <br />
    <a href="#about">About</a>
    ·
    <a href="#download">Download</a>
    ·
    <a href="#documentation">Documentation</a>
    ·
    <a href="CONTRIBUTING.md">Contributing</a>
    ·
    <a href="HACKING.md">Developing</a>
  </p>
</p>

## About

plaind runs on your computer and lets the [Plain](https://github.com/tung1883/plain)
phone use it. One TCP connection carries an interactive shell, a low-detail
mirror of the screen and the list of processes.

> [!CAUTION]
> The transport is plain TCP and the pairing token travels in clear. Use it only on a network you trust, such as Tailscale or a LAN behind a firewall.

## Download

There is no packaged release yet. Build it with Rust:
[Developing plaind](HACKING.md).

## Documentation

```
plaind pair     # mint a pairing token, print its plaind:// link + QR
plaind          # run the daemon (port 8471, or $PLAIND_PORT)
```

Pair once: run `plaind pair` on the computer, scan or paste the link into
**Dev → Add computer** on the phone. The token is trusted from then on
(`~/.config/plaind/paired.txt`, `%APPDATA%\plaind\paired.txt` on Windows).

The transport is plain TCP — bind it to a trusted network (a Tailscale
interface, a LAN behind a firewall). Mutual-auth encryption (Noise) is planned;
today the pairing token is the only credential and it is sent in clear.

- [Full control on Windows](docs/windows-full-control.md): an optional service for administrator windows and UAC prompts.
- [Protocol](PROTOCOL.md)

## Contributing and Developing

Ideas and bug reports are welcome. Read
[Contributing to plaind](CONTRIBUTING.md) before you open a pull request, and
[Developing plaind](HACKING.md) to build it.

## Roadmap and Status

plaind works on a trusted network. It is not safe to expose to others yet.

The plan, roughly in order:

|  #  | Step | Status |
| :-: | --- | :----: |
| 1 | Shell | ✅ |
| 2 | Screen mirror | ✅ |
| 3 | Process list | ✅ |
| 4 | Low CPU use | ❌ |
| 5 | Encrypted transport with both sides authenticated | ❌ |

#### Low CPU use

The daemon uses too much. Measure first, then fix the largest cost.

#### Encrypted transport with both sides authenticated

Today the pairing token travels in clear. Until then, use only trusted networks.

## License

[MIT](LICENSE)
