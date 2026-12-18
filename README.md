# Omen

Transition FX generator instrument with an upright coffin in a storm as its interface: tempo-synced risers, downlifters, impacts, reverse swells, sirens and endless Shepard risers – synthesised, not sampled. Host lock places the event on the grid and lands the slam exactly on the drop, with an optional gap of silence before it. Drag the result straight into your DAW as a WAV. 18 factory presets from INIT RISER to TELEPHONE OMEN.

<img src="docs/screenshot.png" alt="Omen plugin window" width="720">

Free VST3 instrument for Windows by [n-f.pro](https://n-f.pro/tools/omen/). Requirements: Windows 10/11 x64; 64-bit DAW with VST3 instrument support or the Standalone x64 executable (FIRE and a click on the coffin trigger without MIDI); Built with C++20 & JUCE.

## Download

| Version | Date | Files |
|---|---|---|
| [0.1.0](https://github.com/niobiumface/omen-vst/releases/tag/v0.1.0) (latest) | 2026-11-18 | [Omen-0.1.0-VST3.zip](https://github.com/niobiumface/omen-vst/releases/download/v0.1.0/Omen-0.1.0-VST3.zip) · [Omen-0.1.0-Standalone.exe](https://github.com/niobiumface/omen-vst/releases/download/v0.1.0/Omen-0.1.0-Standalone.exe) |

Every version stays available: older builds are kept as releases here and under **Older versions** on the [n-f.pro page](https://n-f.pro/tools/omen/). All downloads of n-f.pro are also collected in [nf-vst-downloads](https://github.com/niobiumface/nf-vst-downloads). Watch this repository (“Releases only”) to get notified about new versions.

## Install

```powershell
Expand-Archive .\Omen-0.1.0-VST3.zip -DestinationPath .
Copy-Item ".\Omen.vst3" "C:\Program Files\Common Files\VST3\" -Recurse
```

PowerShell as administrator, in the folder with the downloaded ZIP. Then rescan plugins in your DAW and load Omen as an instrument.

Before installing, compare the SHA-256 checksum from the release notes: `Get-FileHash .\<file>` in PowerShell. Guide for all common DAWs: [Installing VST3 plugins on Windows](https://n-f.pro/blog/vst3-plugins-installieren/).

## License

GNU AGPL-3.0 – see [LICENSE](LICENSE).
