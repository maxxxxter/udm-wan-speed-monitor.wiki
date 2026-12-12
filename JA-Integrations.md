[概要](JA-Overview) · [インストール](JA-Installation) · [初期設定](JA-Setup) · [機能](JA-Features) · [複数のルーター](JA-Multiple-Routers) · [Home Assistant & Prometheus](JA-Integrations) · [テーマ](JA-Themes) · [トラブルシューティング](JA-Troubleshooting) · [プライバシー](JA-Privacy)

# Home Assistant、Prometheus、Webhook

すべての連携機能は初期状態で **オフ** になっており、あなたがオンにしたときだけ動作します。

## MQTT で Home Assistant と連携

*設定 → 共有 → MQTT*: ブローカーのアドレス、ポート（標準 `1883`）、任意でユーザー、パスワード、**TLS**。

- アプリは **Auto-Discovery** で登録されるため、センサーは Home Assistant に自動で表示されます。
- トピック: `udm_wan/state`（計測値）、`udm_wan/status`（`online`/`offline`）。接頭辞 `udm_wan` は変更できます。
- 古くなった値は、古い数値ではなくオフラインとして通知されます。

## Prometheus / Grafana

*設定 → 共有 → Prometheus*: エンドポイント `http://<PC>:9877/metrics`（ポートは変更可能）。
標準ではこの PC からのみアクセスできます（`127.0.0.1`）。必要に応じて LAN 全体に公開できます。

| メトリクス | 意味 |
|---|---|
| `udm_wan_download_bps` | 現在のダウンロード（bit/s） |
| `udm_wan_upload_bps` | 現在のアップロード（bit/s） |
| `udm_wan_latency_ms` | UDM が計測した Ping（ms） |
| `udm_wan_up` | 1 = オンライン、0 = オフライン |
| `udm_wan_active` | 1 = 現在通信を担当している |
| `udm_wan_period_bytes` | 請求期間内のデータ量 |

## Webhook（ntfy、Discord、Home Assistant）

*設定 → 通知 → Webhook（任意）*: アドレスを入力し、**テスト** で確認します。サービスからの応答が横に表示されます。
以降、アラートと障害の通知がこのアドレスにも送られます。Webhook のアドレスがエクスポートされることはありません。
