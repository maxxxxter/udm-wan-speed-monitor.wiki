[概覽](ZH-Overview) · [安裝](ZH-Installation) · [初始設定](ZH-Setup) · [功能](ZH-Features) · [多台路由器](ZH-Multiple-Routers) · [Home Assistant & Prometheus](ZH-Integrations) · [主題](ZH-Themes) · [疑難排解](ZH-Troubleshooting) · [隱私權](ZH-Privacy)

# 隱私權

- 所有量測值都保存在 **你電腦上** 的 SQLite 檔案中。不需要帳號、沒有雲端、沒有遙測。
- 只有對設定目標的 Ping 和到 GitHub 的更新檢查（可關閉）會連到網際網路。
- Webhook、MQTT、Prometheus 與 DNS 檢查只有在你自己開啟時才會運作。
- 應用程式只透過 **HTTPS** 連線到路由器，並檢查它的憑證。導向其他位址的重新導向會被拒絕。
- 密碼與 API 金鑰以 Windows DPAPI 加密。
- 診斷資料與設定匯出絕不包含密碼、API 金鑰或 Webhook 位址。
- 「打開的鎖頭」只分析 UDM 流量識別所回報的資訊；應用程式絕不會看到內容。
