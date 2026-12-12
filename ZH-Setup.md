[概覽](ZH-Overview) · [安裝](ZH-Installation) · [初始設定](ZH-Setup) · [功能](ZH-Features) · [多台路由器](ZH-Multiple-Routers) · [Home Assistant & Prometheus](ZH-Integrations) · [主題](ZH-Themes) · [疑難排解](ZH-Troubleshooting) · [隱私權](ZH-Privacy)

# 初始設定

應用程式需要 UDM 的讀取權限。有兩種方式。

## 方式 A：本機唯讀帳號（所有版本）

1. 在 UniFi 的 *Settings → Admins & Users*（設定 → 管理員與使用者）中新增一位管理員。
2. 選擇 **僅限本機存取**（不是 UI 帳號），角色設為 **View Only**（唯讀），**不啟用雙重驗證**。
3. 在應用程式的 *設定 → 連線* 中輸入路由器 IP（例如 `192.168.1.1`）、使用者名稱和密碼。

## 方式 B：API 金鑰（UniFi Network 9 以上版本）

1. 在 UniFi Network 的 *Settings → Control Plane → Integrations*（設定 → 控制平面 → 整合）中建立 API 金鑰。
2. 在應用程式的 *設定 → 連線* 中將登入方式選為 **API 金鑰**，然後貼上金鑰。

## 檢查連線並儲存

按一下 **測試連線**。成功後按 **儲存**。應用程式會自動偵測所有 WAN 線路（WAN 1、2、3 …）。

密碼與 API 金鑰會以 Windows DPAPI 加密儲存，只有在這台電腦上用你的 Windows 帳號才能讀取。

## 憑證

第一次連線時，應用程式會記住 UDM 的 HTTPS 憑證，之後每次連線都會檢查。
如果憑證變更了（例如韌體更新後），應用程式會詢問你是否信任新的憑證。
另請參閱 [疑難排解](ZH-Troubleshooting)。

## 其他建議設定

| 頁面 | 內容 |
|---|---|
| 顯示 | 語言（11 種語言）、主題、單位、要顯示的線路、每條 WAN 的自訂名稱、啟動時最小化 |
| 方案與數據量 | 每條線路的簽約頻寬（用於「1 Gbit/s 的 87 %」與方案線）、每月上限、帳單起始日 |
| 通知 | 下載過低、Ping 過高、封包遺失；警示間隔；Webhook |
| 系統 | 隨 Windows 啟動（開機自動啟動）、檢查更新、匯出/匯入設定、儲存診斷資料 |

1.x 版的設定會在第一次啟動時自動匯入。透過 *設定 → 系統 → 匯出設定 … / 匯入設定 …* 可以把設定移到另一台電腦，但不包含密碼、API 金鑰與 Webhook 位址。
