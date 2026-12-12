[概要](JA-Overview) · [インストール](JA-Installation) · [初期設定](JA-Setup) · [機能](JA-Features) · [複数のルーター](JA-Multiple-Routers) · [Home Assistant & Prometheus](JA-Integrations) · [テーマ](JA-Themes) · [トラブルシューティング](JA-Troubleshooting) · [プライバシー](JA-Privacy)

# プライバシー

- すべての計測値は **あなたの PC 上** の SQLite ファイルに保存されます。アカウント不要、クラウドなし、テレメトリなし。
- インターネットに送られるのは、設定した宛先への Ping と GitHub でのアップデート確認（オフにできます）だけです。
- Webhook、MQTT、Prometheus、DNS チェックは、あなた自身がオンにしたときだけ動作します。
- アプリはルーターに **HTTPS** でのみ接続し、その証明書を確認します。別のアドレスへのリダイレクトは拒否されます。
- パスワードと API キーは Windows DPAPI で暗号化されます。
- 診断情報と設定のエクスポートには、パスワード、API キー、Webhook のアドレスは一切含まれません。
- 「開いた鍵」は UDM のトラフィック識別が報告する情報だけを評価します。アプリが通信内容を見ることはありません。
