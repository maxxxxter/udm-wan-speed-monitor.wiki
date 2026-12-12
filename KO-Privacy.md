[개요](KO-Overview) · [설치](KO-Installation) · [초기 설정](KO-Setup) · [기능](KO-Features) · [여러 라우터](KO-Multiple-Routers) · [Home Assistant & Prometheus](KO-Integrations) · [테마](KO-Themes) · [문제 해결](KO-Troubleshooting) · [개인정보 보호](KO-Privacy)

# 개인정보 보호

- 모든 측정값은 **내 PC**의 SQLite 파일에 저장됩니다. 계정, 클라우드, 원격 분석이 없습니다.
- 인터넷으로 나가는 것은 설정한 대상으로의 핑과 GitHub 업데이트 확인(끌 수 있음)뿐입니다.
- Webhook, MQTT, Prometheus, DNS 점검은 사용자가 직접 켰을 때만 동작합니다.
- 앱은 라우터에 **HTTPS**로만 연결하며 라우터의 인증서를 확인합니다. 다른 주소로의 리디렉션은 거부됩니다.
- 비밀번호와 API 키는 Windows DPAPI로 암호화됩니다.
- 진단 정보와 설정 내보내기에는 비밀번호, API 키, Webhook 주소가 절대 포함되지 않습니다.
- "열린 자물쇠"는 UDM의 트래픽 식별 기능이 알려 주는 정보만 분석합니다. 앱은 트래픽 내용을 절대 보지 않습니다.
