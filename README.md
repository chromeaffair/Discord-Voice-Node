# Discord Voice Node (Linux)

An experimental stereo voice node focused on better voice quality and Linux audio support.

This project started with the idea of bringing a better voice experience to Linux. I wanted to experiment with Discord's voice system, stereo audio, and how voice processing could work outside the usual Windows environment.

It's still a work in progress, but the results so far have been really promising.

## Features

- Stereo audio support
- Focus on voice quality
- Linux audio integration (PulseAudio/miniaudio backend; works with PipeWire-Pulse)
- Discord voice processing (RTP/RTCP, Opus encode/decode, DAVE/E2EE)
- Experimental audio pipeline
- Compile-time gain preset builds (10x / 24x / 2x)

## Current Status

The project is still experimental.

Currently not working / limited on Linux:

- Screen sharing
- Camera streaming
- Linux desktop capture is currently a compile-safe stub (not functional)
- Linux tuning popup GUI is stubbed (no Win32/D3D popup window)

More improvements and testing are still needed.

## Gain Preset Builds

The addon supports compile-time gain presets (`DGAIN_PRESET` in `src/addon.cpp`):

| Preset | Script | Label | Default gain (dB) |
|---|---|---:|---:|
| 1 | `npm run build:gain1` | `10x` | `10.0 dB` |
| 2 | `npm run build:gain2` | `24x` | `24.0 dB` |
| 3 | `npm run build:gain3` | `2x`  | `6.0 dB` |

Notes:
- On **preset 3 (`2x`)**, the module creates `~/config.txt` on init with:
  ```text
  Enter Db: 0
  ```

## Build (Linux)

See:
- `DEPENDENCIES.md` for distro packages
- `INSTALL.md` for install/copy commands

Quick build:

```bash
npm install
npm run build
```

Preset builds:

```bash
npm run build:gain1   # 10x
npm run build:gain2   # 24x
npm run build:gain3   # 2x
```

Output binary:

```text
build/Release/discord_voice.node
```

## Install

`scripts/install.js` is currently Windows-oriented. For Linux, use the manual commands in `INSTALL.md` (copy the built `discord_voice.node` into Discord's module folder after backing up the original).

Typical module locations:

- Stable: `~/.config/discord/<app-version>/modules/discord_voice-*/discord_voice/discord_voice.node`
- PTB: `~/.config/discordptb/<app-version>/modules/discord_voice-*/discord_voice/discord_voice.node`
- Canary: `~/.config/discordcanary/<app-version>/modules/discord_voice-*/discord_voice/discord_voice.node`

## Logs / Config

- Native log: `~/.config/discord*/logs/discord_voice_native.log` (depends on Discord build/data dir behavior)
- Preset 3 config file: `~/config.txt` (contains `Enter Db: 0`)

## Project Layout

| Path | Purpose |
|---|---|
| `src/addon.cpp` | N-API surface (Discord JS entry points), init, gain preset handling |
| `src/voice/` | Voice connection, RTP/RTCP, encryption, encode/send/receive/decode |
| `src/audio/` | Audio engine (miniaudio/PulseAudio), jitter buffer, mixer/output |
| `src/video/` | Capture/encode/decode/video sinks (Linux capture currently stubbed) |
| `src/dave/` | DAVE (MLS) session integration |
| `src/tuning/` | Tuning state/persistence and popup hooks |
| `third_party/` | patched libopus, miniaudio, Dear ImGui, vendored headers |

## Credits

The project uses source code from Cypher / https://github.com/LOOF-sys/discord_voice_modules. I just rewrote it for Linux.

Full credit and license information will be maintained in accordance with the original project's license.

## Contributing

Contributions, bug reports, and testing are welcome.

## Disclaimer

This is an unofficial project and is not affiliated with or endorsed by Discord.

## License

LGPL-3.0 (see `LICENSE.md`).
