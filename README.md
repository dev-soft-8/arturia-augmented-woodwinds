<h1 align="center">Arturia Augmented Woodwinds - Hybrid Woodwind Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ffa500?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Arturia Augmented Woodwinds - hybrid woodwind plugin, morph controls, orchestral samples, Windows VST3</i></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Augmented Woodwinds on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://dev-soft-8.github.io/arturia-augmented-woodwinds/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a per-layer sample offset control in the Morph panel that shifts the orchestral layer against the synth layer by up to 200 ms.
* Fixed a crash when loading presets saved with the reverb tail option disabled from the browser sidebar.
* Improved voice allocation so held notes survive a preset switch on the same MIDI channel instead of cutting off.
* Removed the legacy 32-bit VST2 build from the installer package; only VST3 and standalone are shipped now.
* Updated the bundled preset library to revision 4.2 with 18 additional morph snapshots under the Marimbula and Reed stacks.

## Recent releases
​
| Version | Date | Highlights |
|---|---|---|
| 2026.3 | 2026-06-18 | Layer offset control, crash fix, 32-bit VST2 removed |
| 2026.2 | 2026-03-04 | New morph snapshots, standalone audio device fix |
| 2026.1 | 2025-11-20 | Morph automation smoothing, browser search improvements |
| 2025.4 | 2025-08-12 | Reverb model rework, preset browser tagging |
| 2025.3 | 2025-04-29 | First Windows 11 arm64 experimental build |

## Core features

* Pairs orchestral woodwind recordings with synthesized layers, blended by a single Morph control.
* Ships dedicated layers for flute, clarinet, oboe, bassoon, and saxophone families, each with sample and synth stacks.
* Provides macro controls for morph position, layer balance, filter, and space, all exposed as MIDI automation targets.
* Includes a standalone build plus VST3 and AAX instrument formats.
* Runs an internal preset browser with tagging, search, and morph snapshot recall.
* Outputs dry and wet signal paths with an adjustable reverb tail length per preset.
* Supports import and export of user presets as .aupreset files for sharing between machines.

## Migration from previous versions

Version 2026.3 drops the 32-bit VST2 plugin entirely, so any host session still referencing that format will show the instrument as missing until it is reloaded from the VST3 version. Preset files created in 2025.x are still readable, but the older browser tag schema is converted on first open and saved under the new schema. The standalone audio device preferences moved from the per-user AppData root to the dedicated Arturia preferences folder alongside the instrument settings.

Before upgrading, back up the Arturia preferences folder and export any user presets from the browser as .aupreset files to a separate directory. After installing 2026.3, point the browser at that export directory, confirm your tags came across, and reload the affected VST2 tracks in your host as VST3 so the session remaps correctly.

## FAQ

### Can I automate the Morph position across a full arrangement?
​
Yes. Morph position is exposed as a MIDI CC assignable parameter and as a host automation lane in VST3, so you can draw curves over chords or send CC from a controller.

### What happens to my presets if I rename the bundled library layers?

Presets reference layer stacks by stable internal identifier rather than by display name, so renaming layers in the browser does not break existing presets.

### Does the standalone build support multiple MIDI input devices at once?

Yes, the standalone audio settings expose all connected MIDI inputs and lets you enable them individually, with per-device channel filtering.

### Can I run the plugin on a machine without the bundled preset library installed?

The plugin loads and operates, but the morph snapshots under the library tags will be missing until the library package is restored from the installer.

## Notes

Arturia and Augmented Woodwinds are trademarks of Arturia. Windows is a trademark of Microsoft Corporation. This page describes the 2026.3 release and does not represent the vendor; check the official Arturia site for the current version.

<!-- m:a09a3edb5e -->
