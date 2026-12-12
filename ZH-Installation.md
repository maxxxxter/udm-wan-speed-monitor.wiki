[概覽](ZH-Overview) · [安裝](ZH-Installation) · [初始設定](ZH-Setup) · [功能](ZH-Features) · [多台路由器](ZH-Multiple-Routers) · [Home Assistant & Prometheus](ZH-Integrations) · [主題](ZH-Themes) · [疑難排解](ZH-Troubleshooting) · [隱私權](ZH-Privacy)

# 安裝

所有檔案都在 **[Releases → 最新版本](https://github.com/maxxxxter/udm-wan-speed-monitor/releases/latest)**。

| 檔案 | 適合對象 | 說明 |
|---|---|---|
| `UDM-WAN-Speed-Monitor-<Version>.msi` | 大多數使用者 | 只為你的使用者帳號安裝，**不需要系統管理員權限**，並建立開始功能表與桌面捷徑 |
| `udm-wan-speed-monitor-<Version>-portable.zip` | USB 隨身碟，免安裝 | 解壓縮後直接啟動；設定與歷史記錄存放在 EXE 旁的 `Daten` 資料夾 |
| `udm-wan-speed-monitor-<Version>.exe` | 指令碼、進階使用者 | 只有程式本身，設定存放在使用者設定檔中 |
| `SHA256SUMS.txt` | 所有人 | 所有檔案的總和檢查碼 |

## Windows SmartScreen

這些檔案尚未經過數位簽章，因此首次啟動時 Windows 可能會顯示「Windows 已保護您的電腦」。
請按一下 **其他資訊**，再按 **仍要執行**。

## 驗證下載檔案（選用）

```powershell
Get-FileHash .\udm-wan-speed-monitor-<Version>.exe -Algorithm SHA256
```

得到的值必須與 `SHA256SUMS.txt` 中對應的那一行相符。

## 檔案放在哪裡？

| | MSI / 單一 EXE | 可攜式 |
|---|---|---|
| 程式 | `%LOCALAPPDATA%\Maxxter\UDM WAN Speed Monitor`（MSI） | 解壓縮後的資料夾 |
| 設定、歷史記錄、主題、記錄檔 | `%LOCALAPPDATA%\UDM WAN Speed Monitor` | EXE 旁的 `Daten` 資料夾 |

資料夾中有 `config.json`（設定）、`history.sqlite`（歷史記錄）、`themes`（自訂主題）與 `monitor.log`（記錄檔）。

## 更新

- **內建更新：** 應用程式啟動時會到 GitHub 檢查是否有新版本，你同意後會下載、驗證總和檢查碼並自動替換自己。未經你確認不會做任何事。這項檢查可以在設定中關閉。
- **使用 MSI：** 直接執行新的 MSI 檔案即可取代舊版本。設定、歷史記錄與開機自動啟動都會保留。

## 解除安裝

- **MSI：** *Windows 設定 → 應用程式 → 已安裝的應用程式 → UDM WAN Speed Monitor → 解除安裝*。開機自動啟動項目也會一併移除。
- **可攜式：** 刪除資料夾即可。
- 設定與歷史記錄會保留在資料夾中，日後重新安裝時可以再次使用。若想全部移除，請另外刪除 `%LOCALAPPDATA%\UDM WAN Speed Monitor`。

## 從原始碼啟動

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m wanmonitor           # normal starten
python -m wanmonitor --demo    # Beispieldaten ohne Router
```

啟動選項：`--minimized`（在通知區域啟動）、`--demo`（範例資料）、`--version`。
