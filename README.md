<h1 align="center">Vmix Call - Live Call Routing and NDI Output for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat" alt="Version 2026"></p>

<p align="center"><i>Vmix Call - call routing, NDI output, SRT streaming, virtual camera</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vmix Call on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Install Guide</h2>

<p align="center">
  <a href="https://ahmeta2.github.io/vmix-call/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release
​
* Added a per-caller SRT latency field in the Call Routing panel, with values from 120 ms to 2000 ms saved per preset.
* Fixed virtual camera frames stalling for up to two seconds when a caller reconnected over SRT and a new source was selected.
* Improved NDI output discovery so existing receivers reconnect after the app restarts instead of requiring a manual source reselection.
* Removed the legacy DirectShow virtual camera device and replaced it with the single registered Vmix Call Camera output.
* Updated the bundled SRT library to 1.5.4, resolving stalled reconnects on links with packet reordering.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.0 | 2026-02-18 | Per-caller SRT latency, virtual camera rework, SRT 1.5.4 |
| 2026.1.3 | 2026-01-27 | Audio drift fix on NDI outputs, faster source switching |
| 2026.1.0 | 2026-01-08 | Multi-caller mix groups, preset export to file |
| 2025.4.2 | 2025-11-19 | Caller reconnect handling, reduced idle CPU use |
| 2025.4.0 | 2025-10-30 | Virtual camera output, SRT caller input, routing panel redesign |

## Core features

* Routes incoming video calls into one or more studio mixes and keeps each caller on its own mix slot.
* Outputs mixed program video as NDI sources with named channels visible on the local network.
* Publishes a stream to an SRT destination with caller-side encryption and configurable latency.
* Exposes the program mix as a virtual camera device for use in any Windows application that reads webcams.
* Manages caller connections with per-caller audio, mute, and solo controls in the Call Routing panel.
* Saves routing layouts as presets that can be exported and imported as files.
* Hands off output configuration between NDI, SRT, and virtual camera targets without restarting the app.
* Tracks connection state for every caller with reconnect attempts and last-known endpoint details.

## Migration from previous versions

Version 2026.2.0 removes the legacy DirectShow virtual camera device and keeps only the single Vmix Call Camera output, so applications that selected the old device by name need to be pointed at the new one. Presets saved in 2025.4.x are still readable, but their SRT settings default to 200 ms latency until you edit them and re-save. The settings folder moved from `%APPDATA%\Vmix Call` to `%LOCALAPPDATA%\Vmix Call` and is not migrated automatically.

Before upgrading, open the Call Routing panel, choose Export Presets, and save the file somewhere outside the app folder. After the upgrade, use Import Presets on the new installation to restore routing layouts and caller labels, then re-select the virtual camera in any application that referenced the removed DirectShow device. Keep the 2025.4.x installer on hand until all outputs are verified.

## FAQ

### Why do my NDI receivers show the old source name after updating?

Version 2026.2.0 changed the default NDI channel names to include the mix number. Reselect the source on each receiver once, or rename the channel in the NDI Output panel to match the previous name.

### Can two SRT destinations receive the same program mix at once?

Yes. Each SRT output in the Outputs panel has its own destination and latency setting, and multiple outputs can be bound to the same mix without duplicating the encoder.

### Where did my per-caller audio levels go after import?

Preset files from 2025.4.x stored levels as relative offsets and are converted on import to absolute values. Check each caller slot after import and adjust levels that sat near the top of the old scale.
​
### Does the virtual camera feed include caller names or overlays?
​
No. The virtual camera carries the program mix video only. Overlays and caller labels are drawn by the studio mix in the main window and are not part of the camera feed.

## Notes

Vmix Call is an independent Windows application and is not affiliated with, endorsed by, or sponsored by the makers of vMix or any NDI, SRT, or virtual camera vendor. Product names and trademarks are the property of their respective owners and are used for identification only.

<!-- m:788f72df5d -->

