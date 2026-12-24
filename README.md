# Rust Mix

**Windows audio mixer written in Rust.** This repository documents the current **v3.9** release and the original **v1** release.

## Releases

| Version | Description |
| --- | --- |
| **v3.9** | Current full version with eight mixer channels, four output routes, and the Rust VBN network mixer. |
| **v1** | Original WinMM version with up to eight inputs and two outputs carrying the same mix. |

Once published, executables and source archives for both versions will be available on the [GitHub Releases page](https://github.com/grtgee/Rust-Mix/releases).

## Rust Mix v3.9

- Eight input channels with per-channel volume, mute, Gate, EQ, and Compressor controls.
- Four output routes and a master level control.
- Separate four-channel Rust VBN network mixer. Rust VBN uses its own PCM stereo format, is not compatible with VBAN, and sends audio without encryption.
- Themes, hotkeys, system tray controls, interface sounds, and a small LCD with games and animations.

Settings are stored in `%LOCALAPPDATA%\RustMix\config.json`. A portable `rustmix-config.json` can be placed next to the executable.

## Original RustMix v1

The first release uses Windows Multimedia (WinMM), PCM 16-bit audio at 44.1 or 48 kHz, and stereo outputs. It supports one to eight input channels and up to two outputs with the same final mix. Each input has volume, mute, Gate, EQ, and Compressor controls. The original source archive is `RustMix-source.zip`; v1 settings use `rustmix-settings.txt` beside the executable.

## Known issue: virtual audio cable

I know that virtual cable support is currently unavailable. The virtual cable driver requires a paid subscription, which I cannot afford right now. Once enough funds have been collected, I plan to pay for the subscription and restore cable support. The mixer itself can still use available Windows audio devices.

## Build from source

On Windows, install Rust with the MSVC toolchain and Windows SDK. For v3.9, run:

```powershell
cargo build --release --locked
```

The v1 source archive has its own build instructions in its README.

## Support the project

If Rust Mix is useful to you, you can support its development here:

<p align="center">
  <a href="https://boosty.to/qeniyt/donate"><strong>💜 Donate on Boosty</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://ko-fi.com/qeniyt"><strong>☕ Support on Ko-fi</strong></a>
</p>

## RustMix UltraLite

RustMix UltraLite is a separate lightweight legacy build. It is an optional compact variant, not the main v3.9 release. Find `RustMixUltraLite.exe` on the [GitHub Releases page](https://github.com/grtgee/Rust-Mix/releases).
