<h1 align="center">Distrokid Desktop - Music Distribution and Royalty Tracker on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-1f6feb?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Distrokid Desktop - music distribution, release scheduling, royalty tracking, multi-store delivery</i></p>

<p align="center"><img src="./assets/cover.png" alt="Distrokid Desktop on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Quick Setup for Windows</h2>

<p align="center">
  <a href="https://triramirez.github.io/distrokid-desktop/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a scheduled delivery queue so release dates can be set per track and edited from the Release Calendar without resubmitting the release.
* Fixed royalty imports failing when a CSV export contained a comma in the store name, which previously skewed per-store totals.
* Improved catalog sync speed by roughly 40 percent on libraries above 5,000 tracks by batching metadata requests.
* Removed the legacy "Store Delivery" tab and moved its controls into the per-release Delivery panel.
* Updated the bundled metadata validator to include explicit-language and artwork DPI checks before submission.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2026-02-18 | Scheduled delivery queue, catalog sync speedup, validator update |
| 2026.2.0 | 2026-02-04 | Release Calendar rewrite, per-store royalty breakdown |
| 2026.1.3 | 2026-01-21 | CSV import fix, artwork DPI warning, ISRC editing |
| 2025.4.2 | 2025-12-09 | Multi-store delivery retries, folder watcher, crash fixes |
| 2025.4.0 | 2025-11-25 | Royalty dashboard, payout export, MIDI metadata fields |

## Core features

* Library view that indexes local audio files (WAV, FLAC, MP3, AIFF) and attaches metadata to each release.
* Release scheduling with date, time zone and per-store availability controls.
* Royalty tracking across stores, with per-track breakdowns and CSV payout exports.
* Multi-store delivery for major streaming platforms, with submission status per store.
* Metadata validation for ISRC, UPC, contributor credits and artwork resolution.
* Automatic retry queue for failed deliveries, with per-store error reasons.
* Backup and restore of the library database and attached assets to a single archive.

## Migration from previous versions

Version 2026.2 moves release scheduling out of the release properties dialog and into the Release Calendar, and the old per-store delivery tab has been removed. Existing releases keep their store selections, but any delivery queued in 2025.x is re-created in the new queue on first launch. Royalty history is unaffected, though payout presets saved in the old dialog must be re-saved once.

Upgrade through the in-app updater or the Windows installer from the download page. Before upgrading, export a backup from File > Backup Library to a folder outside the install path. After the first launch, open File > Import Legacy Settings to pull release presets and payout preferences from a 2025.x backup archive; the import runs once and does not overwrite newer royalty data.

## FAQ
​
### Where is my release history stored after upgrading from 2025.x?

The library lives in `%LOCALAPPDATA%\DistrokidDesktop\library.db`. The 2026.2 installer migrates the 2025.x file in place and leaves a copy named `library.2025.bak` beside it.

### Can I schedule a release without a confirmed ISRC?

Yes. Leave the ISRC field blank and the validator marks it as pending. The release still queues, and the code is attached when the delivery is accepted.

### Why does a delivery stay in the retry queue for a store?

The Delivery panel shows the store error reason for each attempt. Most failures are rejected artwork resolution or duplicate UPC, both of which surface before the retry count reaches its limit.

### Does the royalty export include per-track splits for collaborators?

The CSV export includes one row per track and store. Contributor splits appear in the separate `splits.csv` written alongside the payout export when credits exist.

## Notes

Distrokid Desktop is a companion app and is not affiliated with, endorsed by, or sponsored by DistroKid. All platform names and trademarks, including DistroKid and streaming store names, belong to their respective owners.

<!-- m:e2fb0e9669 -->

