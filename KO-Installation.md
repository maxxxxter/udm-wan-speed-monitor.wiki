[개요](KO-Overview) · [설치](KO-Installation) · [초기 설정](KO-Setup) · [기능](KO-Features) · [여러 라우터](KO-Multiple-Routers) · [Home Assistant & Prometheus](KO-Integrations) · [테마](KO-Themes) · [문제 해결](KO-Troubleshooting) · [개인정보 보호](KO-Privacy)

# 설치

모든 파일은 **[Releases → 최신 버전](https://github.com/maxxxxter/udm-wan-speed-monitor/releases/latest)**에서 받을 수 있습니다.

| 파일 | 대상 | 참고 |
|---|---|---|
| `UDM-WAN-Speed-Monitor-<Version>.msi` | 대부분의 사용자 | 현재 사용자에게만 설치되며 **관리자 권한이 필요 없습니다**. 시작 메뉴와 바탕 화면 바로 가기를 만듭니다 |
| `udm-wan-speed-monitor-<Version>-portable.zip` | USB 메모리용, 설치 없이 | 압축을 풀고 실행하면 됩니다. 설정과 기록은 EXE 옆의 `Daten` 폴더에 저장됩니다 |
| `udm-wan-speed-monitor-<Version>.exe` | 스크립트용, 고급 사용자 | 프로그램만 들어 있으며, 설정은 사용자 프로필에 저장됩니다 |
| `SHA256SUMS.txt` | 모든 사용자 | 모든 파일의 체크섬 |

## Windows SmartScreen

파일에 아직 디지털 서명이 없습니다. 그래서 처음 실행할 때 Windows가 "Windows의 PC 보호" 메시지를 표시할 수 있습니다.
**추가 정보**를 클릭한 다음 **실행**을 클릭하세요.

## 다운로드 확인(선택 사항)

```powershell
Get-FileHash .\udm-wan-speed-monitor-<Version>.exe -Algorithm SHA256
```

결과 값이 `SHA256SUMS.txt`의 해당 줄과 일치해야 합니다.

## 파일 위치

| | MSI / 단일 EXE | 포터블 |
|---|---|---|
| 프로그램 | `%LOCALAPPDATA%\Maxxter\UDM WAN Speed Monitor`(MSI) | 압축을 푼 폴더 |
| 설정, 기록, 테마, 로그 | `%LOCALAPPDATA%\UDM WAN Speed Monitor` | EXE 옆의 `Daten` 폴더 |

데이터 폴더에는 `config.json`(설정), `history.sqlite`(기록), `themes`(사용자 테마), `monitor.log`(로그)가 있습니다.

## 업데이트

- **내장 기능:** 앱은 시작할 때 GitHub에서 새 버전이 있는지 확인하고, 원하면 내려받아 체크섬을 검사한 뒤 스스로를 교체합니다. 사용자가 확인하기 전에는 아무것도 하지 않습니다. 이 확인은 설정에서 끌 수 있습니다.
- **MSI로:** 새 MSI 파일을 실행하기만 하면 이전 버전이 교체됩니다. 설정, 기록, 자동 시작은 그대로 유지됩니다.

## 제거

- **MSI:** *Windows 설정 → 앱 → 설치된 앱 → UDM WAN Speed Monitor → 제거*. 자동 시작 항목도 함께 삭제됩니다.
- **포터블:** 폴더를 삭제합니다.
- 설정과 기록은 나중에 다시 설치할 때 이어서 쓸 수 있도록 데이터 폴더에 남습니다. 모두 지우려면 `%LOCALAPPDATA%\UDM WAN Speed Monitor`도 삭제하세요.

## 소스 코드에서 실행

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m wanmonitor           # normal starten
python -m wanmonitor --demo    # Beispieldaten ohne Router
```

시작 옵션: `--minimized`(알림 영역에서 시작), `--demo`(샘플 데이터), `--version`.
