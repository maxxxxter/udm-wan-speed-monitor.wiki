[概要](JA-Overview) · [インストール](JA-Installation) · [初期設定](JA-Setup) · [機能](JA-Features) · [複数のルーター](JA-Multiple-Routers) · [Home Assistant & Prometheus](JA-Integrations) · [テーマ](JA-Themes) · [トラブルシューティング](JA-Troubleshooting) · [プライバシー](JA-Privacy)

# インストール

すべてのファイルは **[Releases → 最新バージョン](https://github.com/maxxxxter/udm-wan-speed-monitor/releases/latest)** から入手できます。

| ファイル | 対象 | 補足 |
|---|---|---|
| `UDM-WAN-Speed-Monitor-<Version>.msi` | ほとんどの方 | 現在のユーザーにのみインストールされ、**管理者権限は不要**。スタートメニューとデスクトップにショートカットを作成します |
| `udm-wan-speed-monitor-<Version>-portable.zip` | USB メモリ用、インストール不要 | 展開して起動するだけ。設定と履歴は EXE と同じ場所の `Daten` フォルダーに保存されます |
| `udm-wan-speed-monitor-<Version>.exe` | スクリプト用、上級者向け | プログラム本体のみ。設定はユーザープロファイルに保存されます |
| `SHA256SUMS.txt` | すべての方 | 全ファイルのチェックサム |

## Windows SmartScreen

ファイルにはまだデジタル署名がありません。そのため、初回起動時に Windows が「Windows によって PC が保護されました」と表示することがあります。
**詳細情報** をクリックし、続けて **実行** をクリックしてください。

## ダウンロードの確認（任意）

```powershell
Get-FileHash .\udm-wan-speed-monitor-<Version>.exe -Algorithm SHA256
```

表示された値が `SHA256SUMS.txt` の該当行と一致している必要があります。

## ファイルの保存場所

| | MSI / 単体 EXE | ポータブル版 |
|---|---|---|
| プログラム | `%LOCALAPPDATA%\Maxxter\UDM WAN Speed Monitor`（MSI） | 展開したフォルダー |
| 設定、履歴、テーマ、ログ | `%LOCALAPPDATA%\UDM WAN Speed Monitor` | EXE と同じ場所の `Daten` フォルダー |

データフォルダーには `config.json`（設定）、`history.sqlite`（履歴）、`themes`（カスタムテーマ）、`monitor.log`（ログ）があります。

## アップデート

- **アプリ内蔵:** アプリは起動時に GitHub で新しいバージョンがあるか確認し、希望すればダウンロードしてチェックサムを検証し、自分自身を置き換えます。あなたが確認しない限り何も行われません。この確認は設定でオフにできます。
- **MSI で:** 新しい MSI ファイルを実行するだけで古いバージョンが置き換わります。設定、履歴、自動起動はそのまま引き継がれます。

## アンインストール

- **MSI:** *Windows の設定 → アプリ → インストールされているアプリ → UDM WAN Speed Monitor → アンインストール*。自動起動の登録も一緒に削除されます。
- **ポータブル版:** フォルダーを削除します。
- 設定と履歴は、後で再インストールしたときに引き継げるようデータフォルダーに残ります。すべて削除したい場合は、`%LOCALAPPDATA%\UDM WAN Speed Monitor` も削除してください。

## ソースコードから起動

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m wanmonitor           # normal starten
python -m wanmonitor --demo    # Beispieldaten ohne Router
```

起動オプション: `--minimized`（通知領域で起動）、`--demo`（サンプルデータ）、`--version`。
