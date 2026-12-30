**English** | [日本語](README.ja.md)

# DJ Mix Analyzer 0.3.1 Beta

Explore which tracks you play together, rediscover past favorites and plan a new set. DJ Mix Analyzer imports and analyzes performance histories on your computer.

[Release notes](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/tag/v0.3.1) · [Changelog](CHANGELOG.md) · [Data and privacy](PRIVACY.md) · [Report an issue](https://github.com/kohadachan/dj-mix-analyzer-beta/issues/new?template=bug_report.yml)

**Upgrading from 0.2.6?** Close the earlier app and preserve its complete data folder and existing backups first. Version 0.3.1 uses a separate working library. Edits made there do not sync back to 0.2.6.

## Download

| Platform | Download and SHA-256 |
|---|---|
| macOS · Apple Silicon | [`DJ_Mix_Analyzer_0.3.1_aarch64.dmg`](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/download/v0.3.1/DJ_Mix_Analyzer_0.3.1_aarch64.dmg) · 8.4 MiB<br>`655d703eb034333a3463778a601b2f388f97f5b2eb5858f4d8dfd6b809490f4e` |
| Windows x64 · EXE | [`DJ_Mix_Analyzer_0.3.1_x64-setup.exe`](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/download/v0.3.1/DJ_Mix_Analyzer_0.3.1_x64-setup.exe) · 5.0 MiB<br>`c05a741cff49f934def7b9e257088d82a1f659c9808abf2418edbb72a4708f99` |
| Windows x64 · MSI | [`DJ_Mix_Analyzer_0.3.1_x64_en-US.msi`](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/download/v0.3.1/DJ_Mix_Analyzer_0.3.1_x64_en-US.msi) · 7.1 MiB<br>`09ed1639c806066956d14d7eff715c32b89f9bb2a5c38761779bbd14e94357b9` |

The Mac build runs on Apple Silicon. On Windows x64, choose the EXE for a regular installation or the MSI if your environment requires it. Install just one.

The Mac app has an ad hoc signature and lacks Developer ID signing and Apple notarization. Both Windows installers are unsigned. Your operating system may display a warning. SHA-256 verifies that the file matches this release. It cannot authenticate the publisher.

<details>
<summary>Check the downloaded file</summary>

On macOS, run this command in Terminal.

```bash
shasum -a 256 "$HOME/Downloads/DJ_Mix_Analyzer_0.3.1_aarch64.dmg"
```

In Windows PowerShell, run the line for your installer.

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\DJ_Mix_Analyzer_0.3.1_x64-setup.exe" -Algorithm SHA256
Get-FileHash "$env:USERPROFILE\Downloads\DJ_Mix_Analyzer_0.3.1_x64_en-US.msi" -Algorithm SHA256
```

Compare all 64 characters with the SHA-256 above, ignoring letter case. Stop if the values differ.
</details>

On macOS, open the DMG and copy the app to Applications. On Windows, run the installer you selected. Review any operating system warnings and stop if you are unsure of the source or the file.

## Changes since 0.2.6

- **Recovery and comparison** — Preserve the original library, compare both versions against the migration snapshot and restore backups to a new folder.
- **File review** — Check each import, identify plays with missing titles, undo duplicate exclusions and separate tracks with identical names.
- **Next-track choices** — Explorer shows key colors, compatibility and play counts. `Recorded` shows how often a candidate followed the current track and the last date that happened. If it followed 14 times across 21 recorded transitions, the bar shows `14 / 21` and `66.7%`.
- **More compact tables** — Generator lists seven columns. Energy takes one line per track in Progression. Rediscover keeps the date selector clear of the description. Notices no longer have a left accent.

## Upgrade an existing library

1. **Close 0.2.6.** Keep the entire [data folder](PRIVACY.md), including `dj_history.db` and any WAL, SHM and journal files. Allow space for a verified snapshot, the working copy and temporary files.
2. **Launch 0.3.1.** When prompted, choose `Create verified working copy`. On a fresh installation, choose `Import Sessions` to open the import page.
3. **Check the result.** Open `Settings → General → Library health`, check the location, counts and last performance date, then select `Compare libraries`. Changes made to both libraries are never merged automatically.
4. **Make a backup.** Choose `Create backup`, then `Restore to new folder` to test recovery. Restoring during normal use keeps the current library active.

### Return to 0.2.6

Close 0.3.1 and keep its working library. Reinstall [0.2.6](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/tag/v0.2.6) and use the original library. Never overwrite the original `dj_history.db` with the new `library.db`.

## Import a history

In `Library → Import`, choose `Performance history` for a recorded set or `Playlist or plan` for a draft. Select `Browse Files` or `Browse Folder`. Folders include visible files at the top level.

| Software | What to select |
|---|---|
| Serato DJ | One exported CSV or fixed-width TXT per performance, with column headings, date and start and end times. Raw session files are unsupported. |
| rekordbox | XML containing dated HISTORY entries, or a numbered tab-separated TXT or TSV. Put a date such as `2025-12-31` in each history name or the tab-separated filename. Compatible `master.db` files containing histories are also supported. |
| Traktor | NML containing dated SET entries and matching collection records. Keep track references and locations intact. |
| Soundiiz | CSV with title and artist columns. Choose `Playlist or plan` to keep it out of performance statistics. |

- To resume an interrupted import, select the same files. Committed files are skipped. Review changed files in `Library → Files`.
- Use `Files → Held files → Identify plays` to review missing titles. Use `Separate play` for different versions of a track and `Undo split` to reverse that choice.
- Older Serato TXT histories can lack BPM and key data. In `Fill missing BPM and keys`, review the candidates and select `Use listed sources`. Selecting files through `Choose metadata files` starts processing that selection. Existing values are preserved.

## Analyze and build

- **Analyze** — `Include legacy` includes old histories of unconfirmed origin. `Confirmed only` limits the view to performances identified by the new app. Explore adjacent plays in `Transitions`, set order and energy in `Progression`, and past favorites in `Rediscover`.
- **Build** — Pick the next track in `Explorer` or create a set with `Generator`. A shorter set is a partial result. Find transition details in `Saved`. If a save was interrupted, use `Retry save` or `Confirm receipt`.
- **Export** — In `Build → Saved`, choose Soundiiz CSV, Markdown, rekordbox XML or Traktor NML. Preview the count and filename. Existing files are preserved.
- **Settings** — Choose key notation and check library health in `General`. Map your own comment tags to energy and other categories in `Tags`.

## Limitations and feedback

- This is beta software. XML and NML exports provide metadata references without audio locations. Locating and playing audio in external DJ software has not been verified.
- We tested upgrades and reinstalling the previous version with both installers on Windows virtual machines. We have not tested physical Windows PCs or complete VoiceOver and Narrator workflows.
- Sync exported source histories between computers. Keep live databases off shared and cloud-synced folders. Reimporting source histories alone cannot restore settings or saved sets.
- [Issue reports](https://github.com/kohadachan/dj-mix-analyzer-beta/issues/new?template=bug_report.yml) are public. Keep databases, original histories and backups private. Redact personal paths, track names and comments from screenshots and messages.

## Disclaimer

This software is provided "AS IS" without warranty of any kind. The author shall not be liable for any damages arising from the use or inability to use this software, including but not limited to data loss, equipment malfunction, or any other direct or indirect damages. As beta software, unexpected behavior may occur. Please back up important data before use.

By installing or using this software, you agree to this disclaimer.

## License

All rights reserved. The source code of this software is proprietary.
Installers distributed through this repository are licensed for personal use only.
