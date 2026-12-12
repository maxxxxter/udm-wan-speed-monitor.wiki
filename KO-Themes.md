[개요](KO-Overview) · [설치](KO-Installation) · [초기 설정](KO-Setup) · [기능](KO-Features) · [여러 라우터](KO-Multiple-Routers) · [Home Assistant & Prometheus](KO-Integrations) · [테마](KO-Themes) · [문제 해결](KO-Troubleshooting) · [개인정보 보호](KO-Privacy)

# 테마

**기본 테마 9종:** UniFi(기본), Silberpfeil, Neon, Graphit, Hell, Hoher Kontrast, Terminal, Hacker(문자 비는 끌 수 있음). 또한 radler-labs.de 디자인의 **Radler Labs**(Martian Mono 글꼴 포함).
원하면 테마가 Windows의 라이트/다크 모드를 따르도록 할 수 있습니다.

## 테마 편집기

모든 색상, 글꼴, 그래프 스타일, 레이아웃, 모서리 반경, 불투명도를 실시간으로 바꿀 수 있습니다. **Ctrl+Z**로 되돌리기,
WCAG 기준 대비 경고를 지원합니다. 사용자 테마를 저장하고 `.udmtheme` 파일로 가져오거나 내보낼 수 있습니다.

## 파일로 만드는 사용자 테마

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

빠진 값은 UniFi 테마에서 채워집니다. 가져올 때는 알려진 키와 올바른 색상만 반영되므로,
다른 사람이 만든 파일이라도 문제를 일으킬 수 없습니다. 만든 테마는 [Discussions](https://github.com/maxxxxter/udm-wan-speed-monitor/discussions)에서 자유롭게 공유해 주세요.
