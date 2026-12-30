# Changelog

All notable changes to DJ Mix Analyzer are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.3.1] - 2026-12-30

[0.3.1 Beta をダウンロード / Download 0.3.1 Beta](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/tag/v0.3.1)

### 更新履歴

0.3.0 は内部検証版です。0.2.6 の次の公開版は 0.3.1 です。

- **ライブラリを保護**　旧版のデータを残して検証済みの作業用コピーを作成します。移行時点と旧版・新版の差分を比較し、バックアップから別フォルダへ復元できます。
- **取り込み結果をファイルごとに確認**　タイトルが欠けた再生を保留にし、重複や同名の別曲を確認して修正できます。途中で止まった取り込みは、同じファイルを選び直して再開できます。
- **実演と選曲案を区別**　対象期間と履歴の条件を分析とセット作成で共有します。選曲案は実演の統計から除外します。
- **Explorer で次の曲を比較**　キーを色分けし、相性と再生数を別の列にしました。`Recorded` には直後に流した回数と割合をバーで示し、最後にその順で流した日も表示します。
- **一覧をコンパクトに**　Generator は7列に整理し、遷移の詳細は Saved で確認できます。Progression の Energy 列を1行に戻し、Rediscover の日付選択と説明の重なりを修正しました。通知の左端の強調線も外しました。
- **保存と書き出し**　応答が途切れたときに保存結果を確認し、重複を作らず再試行できます。書き出しで同名のファイルを上書きしません。

旧版を閉じ、データフォルダ全体とバックアップを保全してから移行してください。[0.2.6](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/tag/v0.2.6) に戻す場合は元のライブラリを使います。新版の編集内容は旧版に自動反映されません。

### Highlights

Version 0.3.0 was an internal candidate. Version 0.3.1 is the first public beta since 0.2.6.

- **Library protection** — Make a verified working copy, compare both libraries against the migration snapshot and restore backups into a new folder.
- **File review** — Inspect each import, resolve missing titles, review duplicates and separate different tracks with the same name. Reselect the same files to resume an interrupted batch.
- **Performance history** — Use the same dates and history filter for analysis and set building. Planned playlists stay out of performance statistics.
- **Next-track choices** — Explorer restores key colors, separates key fit from play counts and shows how often a track followed the current one with a bar, percentage and last date.
- **More compact tables** — Generator keeps seven columns and Saved retains transition details. Progression shows one energy value per row. Rediscover keeps the date selector clear of its description. Notices lose the left accent.
- **Saving and exporting** — Check whether a save succeeded and retry without duplicating it. Exports preserve existing files.

Close the old app and keep its full data folder and backups before upgrading. To return to [0.2.6](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/tag/v0.2.6), use the original library. New edits do not sync back.

## [0.2.6] - 2026-06-12

### Added
- SQLite `PRAGMA user_version` schema tracking with migration tests.
- Pre-migration DB backup for existing databases before schema upgrades.
- Parser fixture tests for Serato TXT, Traktor, rekordbox TSV/XML, and Soundiiz imports.
- Frontend Vitest setup and tests for pure utilities.
- `scripts/release.sh` for version bumping, checks, macOS app build, ad-hoc re-signing, create-dmg packaging, checksums, and release notes scaffolding.

### Changed
- Aligned `package.json`, `Cargo.toml`, and `tauri.conf.json` versions to `0.2.6`.
- Enrichment now parses large library files before acquiring the DB mutex, then writes in short batches.
- Project documentation now reflects the Rust + TypeScript app with Python removed.
- Release procedure now uses `codesign` and `create-dmg` instead of manual `hdiutil` steps.

### Fixed
- Startup and DB initialization errors now propagate as setup failures instead of panicking.
- Import worker DB-open failures are reported through import progress errors instead of panicking the thread.
- DB migrations now run in a transaction and only tolerate/log duplicate-column legacy cases.
- React hook dependency warnings are fixed without suppressions.
- DMG and release output artifacts are ignored by git.

### Removed
- Legacy Python package, CLI, `pyproject.toml`, and `uv.lock`.

## [0.2.5] - 2026-03-09

### Added
- Serato 4.0.x CSV import support, including Japanese locale headers.

### Fixed
- rekordbox `master.db` decryption and enrich logging.

## [0.2.4] - 2026-03-06

### Added
- Direct rekordbox `master.db` import.

### Fixed
- Practice date calculation.
- Duplicate session handling.
- CSV injection risk in exports.
- Lint issues.

## [0.2.3] - 2026-03-06

### Fixed
- rekordbox XML import issues.
- Table header display issues.
- Generator suggestion behavior.

## [0.2.2] - 2026-03-06

### Added
- Per-app import guide with export instructions for Serato, rekordbox, and Traktor.
- Onboarding hints and empty states.

### Changed
- Improved explorer fit badges, table header alignment, select styling, and data guidance.
- Restored Dashboard sections for top artists, play-count distribution, freshness, and opener/closer analysis.
- Improved Tag Mapping editor layout and inline editing.

## [0.2.1] - 2026-03-05

### Fixed
- JSX namespace build error by using the ReactNode type.

## [0.2.0] - 2026-03-03

### Added
- Full Rust backend and React UI for the Tauri desktop app.
- Analysis features, export formats, and unified error handling.
- Track filters, inline detail, and network graph enhancements.
- App icon updates and improved DJ library detection.

### Fixed
- Serato TXT parser wide-character extraction.
- Poisoned DB lock recovery.
- Windows CI cache behavior for icon changes.
