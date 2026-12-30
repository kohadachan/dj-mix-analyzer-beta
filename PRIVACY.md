**English** | [日本語](PRIVACY.ja.md)

# Privacy Policy

Last updated: 2026-12-30

## Overview

DJ Mix Analyzer imports play histories, analyzes them and builds setlists on your device. These features do not send your library or history to the developer. If you choose a synced folder or a shared drive, files may be shared according to the settings of that service or device.

### 1. Network communication

We checked the application code and configuration for the 0.3.1 builds.

- The Rust application code has no function that uploads your history. The dependency trees for Apple Silicon and Windows x64 builds do not include `reqwest`, `hyper` or `ureq`.
- The interface requests data from the local application. Its connection policy is `connect-src ipc: http://ipc.localhost`.
- Tauri permissions are `core:default` and `dialog:default`. The app enables no network plugin.

### 2. File access

- Imports read the files you select, eligible files in selected folders and the app's library. Original histories and DJ software libraries are opened for reading.
- To suggest BPM and key sources, `Library → Import` checks standard locations such as Music and Documents, configured paths, and specific locations on mounted volumes under `/Volumes` on macOS or drives D through Z on Windows. Detection can read files to identify their format. Choose `Use listed sources` to process suggestions. Choosing metadata files or a metadata folder directly starts processing that selection.
- Migration and recovery read the old library or a backup. They create working databases, comparison snapshots, verification hashes, recovery folders and SQLite companion files.
- Exports and diagnostic reports remain in your selected folder or download location.

### 3. External Processes

The app uses no external conversion program to import or analyze histories. It displays the interface in the operating system's WebView, which may start its own processes.

### 4. Telemetry

No usage data collection, crash reporting, or analytics tracking is implemented.

### 5. Stored data

- File names, dates, times, track order, duration, titles, artists, BPM, keys, comments and other imported metadata
- Import observations, corrections, exclusions, tag mappings, display settings, export and metadata source paths, saved setlists and transition records

Names, paths and comments may contain personal information. Backups contain library data too.

Review `Settings → General → Library health → Preview diagnostic report` before saving. The report includes versions, a generation identifier, counts, dates and operation status. It omits track names, comments and file paths. The app clears operation summaries older than 30 days on startup and when starting a job. Manage exported reports and backups separately.

### 6. Storage locations

| OS | Original 0.2.6 library | Working area in 0.3.1 |
|---|---|---|
| macOS | `~/Library/Application Support/com.kohadachan.dj-mix-analyzer/dj_history.db` | `~/Library/Application Support/com.kohadachan.dj-mix-analyzer/library-v2/` |
| Windows | `%APPDATA%\com.kohadachan.dj-mix-analyzer\dj_history.db` | `%LOCALAPPDATA%\com.kohadachan.dj-mix-analyzer\library-v2\` |

The `current` file identifies the active generation containing `library.db`. Migration preserves the original library. Keep live databases out of cloud sync.

### 7. Uninstalling and removing data

Data can remain after uninstalling. If you choose to remove it, close the app and preserve anything you still need first. Check both storage locations, separate backups, exports and diagnostic reports. Keep the original DJ software library separate.

## Scope

This description covers data processing in the app. It does not cover independent network activity by the installer, operating system, WebView or file sync services.

## Contact

For privacy-related questions, please reach out via [Issues](https://github.com/kohadachan/dj-mix-analyzer-beta/issues).

Issues are public. Keep databases, backups, original histories and personal information private.
