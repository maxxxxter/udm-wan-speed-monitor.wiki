[概覽](ZH-Overview) · [安裝](ZH-Installation) · [初始設定](ZH-Setup) · [功能](ZH-Features) · [多台路由器](ZH-Multiple-Routers) · [Home Assistant & Prometheus](ZH-Integrations) · [主題](ZH-Themes) · [疑難排解](ZH-Troubleshooting) · [隱私權](ZH-Privacy)

# Home Assistant、Prometheus 與 Webhook

所有介接功能出廠時都是 **關閉** 的，只有在你開啟後才會運作。

## 透過 MQTT 連接 Home Assistant

*設定 → 分享 → MQTT*：代理伺服器位址、連接埠（預設 `1883`），可選擇填入使用者、密碼與 **TLS**。

- 應用程式透過 **Auto-Discovery** 自動註冊，感測器會自己出現在 Home Assistant 中。
- 主題：`udm_wan/state`（量測值）、`udm_wan/status`（`online`/`offline`）。前綴 `udm_wan` 可以自訂。
- 過時的數值會回報為離線，而不是舊的數字。

## Prometheus / Grafana

*設定 → 分享 → Prometheus*：端點 `http://<PC>:9877/metrics`（連接埠可自訂）。
預設只能從這台電腦存取（`127.0.0.1`）；需要時也可以開放給整個區域網路。

| 指標 | 意義 |
|---|---|
| `udm_wan_download_bps` | 目前下載速度，單位 bit/s |
| `udm_wan_upload_bps` | 目前上傳速度，單位 bit/s |
| `udm_wan_latency_ms` | UDM 量得的 Ping，單位 ms |
| `udm_wan_up` | 1 = 上線，0 = 離線 |
| `udm_wan_active` | 1 = 目前正在承載流量 |
| `udm_wan_period_bytes` | 帳單週期內的數據量 |

## Webhook（ntfy、Discord、Home Assistant）

*設定 → 通知 → Webhook（選填）*：輸入位址並按 **測試** 檢查；服務的回應會顯示在旁邊。
之後警示與中斷通知也會傳送到這個位址。Webhook 位址絕不會被匯出。
