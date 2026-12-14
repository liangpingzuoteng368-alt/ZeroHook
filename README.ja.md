# ZeroHook（日本語・非公式フォーク）

これは [GS-ZeroHook/ZeroHook](https://github.com/GS-ZeroHook/ZeroHook) の非公式フォークです。画面に出る文言を日本語にしています。ライセンスは **GNU General Public License v3.0（GPL-3.0）** です（[LICENSE](LICENSE)）。保証はありません。

公式版の英語 README は [README.md](README.md)、詳しい英語の説明（87 ページ）は [docs/ZeroHook-Documentation.pdf](docs/ZeroHook-Documentation.pdf) のままです。PDF は訳していません。

## このフォークで変えたこと

- ボタン、タブ、ツールチップ、ダイアログ、ガイド、画面に出る状態表示とアクティビティログを、実行時に `i18n/ja-JP.json` で日本語へ置き換えます。
- レジストリ名、サービス名、タスク名、ファイルパス、コードが照合に使う識別子は英語のままです。動きは変えていません。
- フォントは Yu Gothic UI、なければ Meiryo、それもなければ Segoe UI です。
- **更新確認の向き先は `liangpingzuoteng368-alt/ZeroHook` だけ**です（`ZeroHook.ps1` の `$UpdateRepo`）。公式の `GS-ZeroHook/ZeroHook` の英語版で、知らないうちに上書きされることはありません。
- 「更新を自動でインストール」はこれまでどおり **既定でオフ** です。このフォークにリリースがまだ無いあいだ、起動時の確認は GitHub が 404 を返してもダイアログは出さず、ログに警告が残るだけです。
- **更新履歴（Patch notes）は英語のまま**です。量が多いため訳していません。

## 動かし方（Windows 10 / 11）

管理者として PowerShell 5.1 を開き、このフォルダで:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\ZeroHook.ps1
```

`i18n\ja-JP.json` は `ZeroHook.ps1` と同じフォルダの `i18n` に置いたままにしてください。スクリプトは UTF-8（BOM 付き）でそのファイルを読みます。ファイルが無いときは英語のまま動きます。

初回は説明が出るだけです。ブロックは **すべてブロック** を押したときだけ適用されます。戻すときは **選択して元に戻す** または **すべて元に戻す** です。

## exe を作る

Windows 上で、.NET SDK か Visual Studio があるとき:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Build-ZeroHook.ps1
```

`ZeroHook.exe` は `ZeroHook.ps1` と `i18n\ja-JP.json` を中に埋め込みます。exe だけを別の場所へ置いても日本語のままです。ビルドした exe は未署名です。

## 文字列の場所

| 場所 | 内容 |
| --- | --- |
| `i18n/ja-JP.json` | 英語の文をキーにした日本語（`map`）と、数値が入る文の正規表現（`patterns`） |
| `ZeroHook.ps1` の `Get-ZhUi` | 表示の直前に辞書を当てる。スクリプト本体は ASCII のまま |
| `launcher/ZeroHookLauncher.cs` | 起動画面の「起動しています...」と、起動できないときのメッセージ |

パッチノートの本文は `Get-PatchNotes` に英語のまま残しています。
