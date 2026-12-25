# 아케이드 (arcade) — 가족 미니게임 모음

가족이 함께 즐기는 미니게임을 한곳에 모은 정적 웹 페이지입니다.

**라이브:** https://thendp83.github.io/arcade/

## 지금 있는 게임

- **🎮 테트리스** — https://thendp83.github.io/arcade/tetris/
  - 24줄 여유 보드
  - `↑` 반시계 회전 (`X` 시계 / `Z` 반시계), `←` `→` 이동, `↓` 소프트 드롭, `Space` 하드 드롭
  - 아이폰 터치 조작과 PC 키보드 모두 지원
- **🚢 뚜셰-쿨레** — https://thendp83.github.io/arcade/touche-coule/
  - 프랑스 해전 보드게임(Touché-coulé) — 10×10 바다에 숨은 적 함선 다섯 척을 먼저 모두 격침하면 승리
  - 1인 AI 대전(`똑똑(Malin)` / `쉬움(Facile)`) · 같은 폰 가림막 2인 대전
  - **온라인 1:1 · 각자 폰 대전** — 4자리 방 코드 또는 `?room=CODE` 초대 링크로 실시간 연결 (MQTT over WSS 중계). 함대는 게임이 끝날 때까지 서로에게 전송되지 않고, 명중 시 연속 공격 규칙은 호스트가 정해 동기화, 이모지 반응 · 재대결 · 연결 끊김 재접속 지원. 상대가 없으면 8초 뒤 `방을 찾을 수 없어요`로 안내
  - 함선 배치 — 반투명 미리보기로 자리를 잡고 `배치 확정`(또는 같은 칸 한 번 더 탭), 회전·자동 배치 지원
  - 아이폰 터치 조작 (배치 회전 `R`, 닫기 `Esc` 키 지원)

## 구조

- `index.html` — 게임을 고르는 런처 홈
- `tetris/index.html` — 테트리스 미니앱 (빌드·의존성 없는 단일 HTML 파일)
- `touche-coule/index.html` — 뚜셰-쿨레 미니앱 (빌드·의존성 없는 단일 HTML 파일)
- `404.html` — 없는 주소로 들어왔을 때 보여 주는 안내 페이지
- `.nojekyll` — GitHub Pages에서 Jekyll 없이 그대로 서빙
- `favicon.svg` — 아케이드 아이콘

## 메모

- 빌드 단계도 외부 의존성도 없습니다. 파일을 그대로 열거나 어떤 정적 호스팅에 올려도 동작합니다.
- 온라인 1:1 대전만 예외적으로 mqtt.js 클라이언트(`unpkg.com/mqtt@5.10.3`, jsDelivr 폴백)를 필요할 때 불러오며, 중계는 공용 WSS MQTT 브로커(`broker.emqx.io:8084`, `broker.hivemq.com:8884`, `test.mosquitto.org:8081`, `public.cloud.shiftr.io`, `mqtt.eclipseprojects.io` — 동시에 붙어 먼저 살아나는 곳 사용)를 씁니다. 방 코드 4자리는 토픽 `tc-park-v2/{CODE}/h2g` · `g2h`로 바뀌고, 게스트가 `join`을 보내 호스트가 `welcome`으로 답하는 핸드셰이크 뒤 둘 다 핸드셰이크가 오간 브로커 하나에 고정됩니다. 불러오지 못하면 로비에 안내 문구(브라우저에서 https://thendp83.github.io/arcade/touche-coule/ 로 열기)가 뜨고 나머지 모드는 그대로 동작합니다.
- 최고 기록은 브라우저(localStorage)에만 저장되며 어디에도 전송되지 않습니다.
