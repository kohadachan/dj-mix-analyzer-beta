[English](README.md) | **日本語**

# DJ Mix Analyzer 0.3.1 Beta

プレイ履歴から、よくつなぐ曲や最近使っていない曲を探し、次のセットを組み立てるデスクトップアプリです。取り込みと分析は手元の端末で行います。

[リリースノート](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/tag/v0.3.1) ・ [バージョンアップ履歴](CHANGELOG.md) ・ [データの取り扱い](PRIVACY.ja.md) ・ [不具合を報告](https://github.com/kohadachan/dj-mix-analyzer-beta/issues/new?template=bug_report.yml)

**旧版をご利用の方へ**　更新前にアプリを終了し、元のデータフォルダ全体とバックアップを保全してください。0.3.1 は別の作業用ライブラリを使います。新版の変更は旧版に自動反映されません。

## ダウンロード

| 対象 | ダウンロードと SHA-256 |
|---|---|
| macOS · Apple Silicon | [`DJ_Mix_Analyzer_0.3.1_aarch64.dmg`](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/download/v0.3.1/DJ_Mix_Analyzer_0.3.1_aarch64.dmg) · 8.4 MiB<br>`655d703eb034333a3463778a601b2f388f97f5b2eb5858f4d8dfd6b809490f4e` |
| Windows x64 · EXE | [`DJ_Mix_Analyzer_0.3.1_x64-setup.exe`](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/download/v0.3.1/DJ_Mix_Analyzer_0.3.1_x64-setup.exe) · 5.0 MiB<br>`c05a741cff49f934def7b9e257088d82a1f659c9808abf2418edbb72a4708f99` |
| Windows x64 · MSI | [`DJ_Mix_Analyzer_0.3.1_x64_en-US.msi`](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/download/v0.3.1/DJ_Mix_Analyzer_0.3.1_x64_en-US.msi) · 7.1 MiB<br>`09ed1639c806066956d14d7eff715c32b89f9bb2a5c38761779bbd14e94357b9` |

Mac は Apple Silicon 用です。Windows x64 は通常 EXE 版、MSI が必要な環境では MSI 版のどちらか一方を選びます。

Mac 版はアドホック署名で、Developer ID 署名と Apple の公証はありません。Windows 版の EXE と MSI は未署名です。OS が警告を表示する場合があります。SHA-256 は配布ファイルとの一致を確認するための値で、発行元の身元は保証しません。

<details>
<summary>ダウンロードしたファイルを確認する</summary>

macOS のターミナルで次のコマンドを実行します。

```bash
shasum -a 256 "$HOME/Downloads/DJ_Mix_Analyzer_0.3.1_aarch64.dmg"
```

Windows の PowerShell では選んだファイルの行だけを実行します。

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\DJ_Mix_Analyzer_0.3.1_x64-setup.exe" -Algorithm SHA256
Get-FileHash "$env:USERPROFILE\Downloads\DJ_Mix_Analyzer_0.3.1_x64_en-US.msi" -Algorithm SHA256
```

大文字と小文字を区別せず、上の SHA-256 と全桁を比較します。一致しない場合はインストールを中止してください。
</details>

Mac では DMG を開き、アプリを Applications にコピーします。Windows では選んだインストーラーを起動します。OS が起動を制限した場合は警告を確認し、配布元や内容に確信が持てない場合は中止してください。

## 0.2.6 からの主な変更

- **復旧と比較**　旧版の原本を残したまま、移行時点・旧版・新版の差分を確認できます。バックアップは別フォルダへ復元できます。
- **履歴の見直し**　ファイルごとに結果を確認できます。曲名が空の再生は保留になり、重複候補の除外や同名の別曲の分割を取り消せます。
- **曲の比較**　Explorer ではキーの色、相性、再生数を見比べられます。`Recorded` は今の曲の直後に流した回数・割合・最終日です。例えば、次の曲が記録された21回のうち14回を占める候補は `14 / 21` と `66.7%` のバーで示します。
- **一覧の整理**　Generator の結果を7列にまとめ、Progression の Energy を1行にしました。Rediscover の日付選択が説明文に重なる問題を直し、通知の左端の強調線を外しました。

## 更新する場合

1. **旧版を終了します。** [データの保存場所](PRIVACY.ja.md) で `dj_history.db` と WAL・SHM・journal などの付随ファイルを一緒に保全します。検証用の退避、作業用コピー、一時ファイルのための空き容量を確保します。
2. **0.3.1 を起動します。** 旧版の移行を案内されたら `Create verified working copy` を選びます。初めて使う方は `Import Sessions` を選ぶと、履歴の取り込み画面へ進めます。
3. **結果を照合します。** `Settings → General → Library health` で保存先、件数、最終日を確認します。移行時は `Compare libraries` で差分を確認します。両方を編集しても自動統合されません。
4. **バックアップを作ります。** `Create backup` で退避し、`Restore to new folder` で別フォルダへ復元します。通常起動中は復元しても使用中のデータは切り替わりません。

### 0.2.6 へ戻すには

0.3.1 を終了し、新しい作業用ライブラリも保管します。[0.2.6 の配布ページ](https://github.com/kohadachan/dj-mix-analyzer-beta/releases/tag/v0.2.6) から元のアプリを入れ直し、元のライブラリを開きます。0.3.1 の `library.db` を旧版の `dj_history.db` に上書きしないでください。

## 履歴を取り込む

`Library → Import` で実演は `Performance history`、選曲案は `Playlist or plan` を選びます。`Browse Files` または `Browse Folder` を使ってください。フォルダ指定の対象は直下の表示ファイルです。

| ソフト | 用意するデータ |
|---|---|
| Serato DJ | 1回の実演ごとに書き出した CSV または固定幅 TXT。見出し・日付・開始と終了の時刻を残します。Raw Session ファイルは対象外です。 |
| rekordbox | 日付付きの HISTORY を含む XML、またはファイル名に日付を入れた連番付きのタブ区切り TXT／TSV。履歴名やファイル名には `2025-12-31` のように日付を入れます。対応する履歴入りの `master.db` も読み込めます。 |
| Traktor | 日付付きの SET と対応するコレクションを含む NML。曲の参照と位置情報を残します。 |
| Soundiiz | 曲名とアーティストを含む CSV。`Playlist or plan` として取り込み、実演の集計から除外します。 |

- 処理を中断した場合は、同じファイルを選び直します。確定済みの分はスキップします。変更されたファイルは `Library → Files` で確認してください。
- `Files → Held files → Identify plays` で曲名のない再生を確認します。同名の別曲は `Separate play` で分け、必要なら `Undo split` で戻せます。
- 古い Serato TXT には BPM やキーが入っていないことがあります。`Fill missing BPM and keys` から候補を確認して `Use listed sources` を押すか、`Choose metadata files` で選ぶと補完が始まります。既存の値は維持します。

## 分析とセット作成

- **Analyze**　`Include legacy` は旧版の由来未確認の履歴も含み、`Confirmed only` は新版で実演として登録した履歴に限定します。`Transitions` で実際に隣り合った曲、`Progression` で曲順とエネルギー、`Rediscover` で以前よく使った曲を確認できます。
- **Build**　`Explorer` で次の曲を選び、`Generator` で指定条件に沿ったセットを作成します。指定曲数に届かない場合は部分結果です。遷移の根拠は `Saved` に残ります。保存の応答が途切れたときは `Retry save` または `Confirm receipt` を選びます。
- **書き出し**　`Build → Saved` から Soundiiz CSV、Markdown、rekordbox XML、Traktor NML を選べます。プレビューで件数とファイル名を確認します。同名ファイルは上書きしません。
- **Settings**　`General` でキー表記やライブラリの状態を確認し、`Tags` でコメント内のタグとエネルギーなどの対応を設定します。

## 制限事項と報告

- ベータ版です。XML／NML の書き出しはメタデータ参照用で、音源の場所は含みません。外部の DJ ソフトで実曲を解決して再生できるかは未確認です。
- Windows では仮想環境で EXE と MSI の両方を使い、旧版からの更新と旧版の再インストールを確認しました。物理 PC での動作と、VoiceOver・Narrator による一連の操作は未確認です。
- 機材間では履歴の書き出しファイルだけを同期します。動作中の DB をクラウドや共有フォルダで同期しないでください。原本の再取り込みだけでは設定や保存済みセットなどは復元できません。
- [不具合報告](https://github.com/kohadachan/dj-mix-analyzer-beta/issues/new?template=bug_report.yml) は公開されます。DB や履歴原本を添付せず、画像やメッセージに含まれるパス、曲名、コメントは伏せてください。

## 免責事項

本ソフトウェアは「現状のまま（AS IS）」で提供されます。作者は、本ソフトウェアの使用または使用不能に起因するいかなる損害（データの損失、機器の不具合、その他一切の直接的・間接的損害を含む）についても責任を負いません。ベータ版のため、予期しない動作が発生する可能性があります。使用にあたっては、重要なデータのバックアップを事前に行ってください。

本ソフトウェアをインストールまたは使用された場合、この免責事項に同意されたものとみなします。

## ライセンス

All rights reserved. このソフトウェアのソースコードは非公開です。
本リポジトリで配布されるインストーラーは、個人利用目的でのみ使用できます。
