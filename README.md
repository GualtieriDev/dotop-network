# Network

A module for [dotop](https://github.com/GualtieriDev/dotop), the process monitor for the Windows terminal. What you download ↓ and upload ↑ each second, by Wi-Fi or cable. It counts the traffic and never reads what is in it.

**To install it,** open dotop, press `S`, choose *Available modules* and then *Network*. Nothing has to be downloaded from here.

**What it reads:** the counters that Windows keeps of each network adapter, once a second. It opens no connection and captures no packets. With several adapters it adds up the real ones, and leaves out loopback and tunnels so that nothing counts twice.

**Units:** the ones chosen for all of dotop, MiB/s or Mbit/s.

It runs on 64-bit Windows 10 and 11, without administrator rights or telemetry.

## Build
```powershell
cargo test
.\try.cmd C:\path\to\dotop.exe
```
See [CONTRIBUTING.md](CONTRIBUTING.md) to work on it.

## License
Copyright © 2026 Exequiel Gualtieri. [AGPL-3.0-only](LICENSE), with the additional terms in [NOTICE](NOTICE).
