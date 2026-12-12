[개요](KO-Overview) · [설치](KO-Installation) · [초기 설정](KO-Setup) · [기능](KO-Features) · [여러 라우터](KO-Multiple-Routers) · [Home Assistant & Prometheus](KO-Integrations) · [테마](KO-Themes) · [문제 해결](KO-Troubleshooting) · [개인정보 보호](KO-Privacy)

# Home Assistant, Prometheus, Webhook

모든 연동 기능은 기본적으로 **꺼져** 있으며, 사용자가 켰을 때만 동작합니다.

## MQTT로 Home Assistant 연동

*설정 → 공유 → MQTT*: 브로커 주소, 포트(기본 `1883`), 선택 사항으로 사용자, 비밀번호, **TLS**.

- 앱이 **Auto-Discovery**로 등록되므로 센서가 Home Assistant에 자동으로 나타납니다.
- 토픽: `udm_wan/state`(측정값), `udm_wan/status`(`online`/`offline`). 접두사 `udm_wan`은 바꿀 수 있습니다.
- 오래된 값은 이전 숫자가 아니라 오프라인으로 보고됩니다.

## Prometheus / Grafana

*설정 → 공유 → Prometheus*: 엔드포인트 `http://<PC>:9877/metrics`(포트 변경 가능).
기본적으로 이 PC에서만 접근할 수 있으며(`127.0.0.1`), 원하면 LAN 전체에서 접근하도록 할 수 있습니다.

| 메트릭 | 의미 |
|---|---|
| `udm_wan_download_bps` | 현재 다운로드(bit/s) |
| `udm_wan_upload_bps` | 현재 업로드(bit/s) |
| `udm_wan_latency_ms` | UDM 기준 핑(ms) |
| `udm_wan_up` | 1 = 온라인, 0 = 오프라인 |
| `udm_wan_active` | 1 = 현재 트래픽을 처리 중 |
| `udm_wan_period_bytes` | 청구 기간 동안의 데이터 사용량 |

## Webhook(ntfy, Discord, Home Assistant)

*설정 → 알림 → Webhook(선택 사항)*: 주소를 입력하고 **테스트**로 확인합니다. 서비스의 응답이 옆에 표시됩니다.
이후 경고와 장애 알림이 이 주소로도 전송됩니다. Webhook 주소는 절대 내보내지지 않습니다.
