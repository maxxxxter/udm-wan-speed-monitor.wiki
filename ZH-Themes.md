[概覽](ZH-Overview) · [安裝](ZH-Installation) · [初始設定](ZH-Setup) · [功能](ZH-Features) · [多台路由器](ZH-Multiple-Routers) · [Home Assistant & Prometheus](ZH-Integrations) · [主題](ZH-Themes) · [疑難排解](ZH-Troubleshooting) · [隱私權](ZH-Privacy)

# 主題

**9 種內建主題：** UniFi（預設）、Silberpfeil、Neon、Graphit、Hell、Hoher Kontrast、Terminal 與 Hacker（字元雨可以關閉）。 另有 radler-labs.de 風格的 **Radler Labs**（內附 Martian Mono 字型）。
你也可以讓主題跟隨 Windows 的淺色或深色模式。

## 主題編輯器

即時調整每一種色彩、字型、圖表樣式、版面、圓角半徑與不透明度。按 **Ctrl+Z** 可以復原，
並提供依 WCAG 標準的對比度警告。可以儲存自訂主題，也能以 `.udmtheme` 格式匯入與匯出。

## 用檔案建立自訂主題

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

缺少的數值會從 UniFi 主題補上。匯入時只會採用已知的鍵與有效的色彩，
因此來路不明的檔案也不會造成任何影響。歡迎到 [Discussions](https://github.com/maxxxxter/udm-wan-speed-monitor/discussions) 分享你的主題。
