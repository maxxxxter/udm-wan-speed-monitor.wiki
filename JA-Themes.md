[概要](JA-Overview) · [インストール](JA-Installation) · [初期設定](JA-Setup) · [機能](JA-Features) · [複数のルーター](JA-Multiple-Routers) · [Home Assistant & Prometheus](JA-Integrations) · [テーマ](JA-Themes) · [トラブルシューティング](JA-Troubleshooting) · [プライバシー](JA-Privacy)

# テーマ

**組み込みテーマ 9 種類:** UniFi（標準）、Silberpfeil、Neon、Graphit、Hell、Hoher Kontrast、Terminal、Hacker（文字の雨はオフにできます）。 さらに radler-labs.de と同じ見た目の **Radler Labs**（Martian Mono フォント同梱）。
必要に応じて、テーマを Windows のライト / ダークモードに合わせることもできます。

## テーマエディター

色、フォント、グラフのスタイル、レイアウト、角の丸み、不透明度をすべてリアルタイムで変更できます。**Ctrl+Z** で元に戻せ、
WCAG に基づくコントラスト警告もあります。カスタムテーマを保存したり、`.udmtheme` としてインポート / エクスポートしたりできます。

## カスタムテーマをファイルで作る

```json
{
  "schema": 1,
  "name": "Mein Theme",
  "dark": true,
  "colors": { "background": "#05070c", "card": "#0f1724", "text": "#eff8ff", "down": "#39ff14", "up": "#00e5ff" },
  "graph_style": "area",
  "layout": "standard",
  "radius": 10
}
```

足りない値はテーマ UniFi から補われます。インポート時には既知のキーと有効な色だけが取り込まれるため、
他人が作ったファイルでも悪さをすることはありません。作ったテーマはぜひ [Discussions](https://github.com/maxxxxter/udm-wan-speed-monitor/discussions) で共有してください。
