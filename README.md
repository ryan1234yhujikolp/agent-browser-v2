# Agent Browser v2 — AI 에이전트 전용 브라우저

사람용 브라우저를 AI가 사진으로 보며 조작하는 대신, 브라우저를 상주
데몬으로 켜 두고 버튼·입력칸·링크를 id 붙은 구조화 JSON(의미 스냅샷)으로
읽어 도구 호출로 바로 조작합니다. 스크린샷은 필요할 때만 씁니다.

- 상주 데몬: 브라우저가 계속 켜져 있어 호출마다 다시 켜지 않습니다
- 의미 스냅샷: 기본값 압축+뷰포트+diff, 포털형 페이지 자동 축소
- 도구 호출: MCP(HTTP/stdio), HTTP API, CLI
- 리소스·광고 차단, 병렬 탭, 폼 일괄 입력, 다운로드/업로드
- 캡차·봇 챌린지는 감지해 사람에게 넘깁니다. 우회하지 않습니다

## 원클릭 설치 (Windows)

1. 이 저장소를 내려받아 압축을 풉니다.
2. `install.bat`을 더블클릭합니다. Python이 없으면 설치 안내와
   다운로드 페이지가 열립니다. Python 3.11 이상이 필요하며,
   설치할 때 "Add python.exe to PATH"를 체크하세요.
3. 설치가 끝나면 `run.bat`을 더블클릭합니다. 서버가 켜지고
   `http://127.0.0.1:8765/mcp`로 AI 에이전트를 연결할 수 있습니다.
   종료는 실행 창을 닫으면 됩니다.

## 직접 설치 (Python 3.11 이상)

```bash
git clone <이 저장소>
cd agent-browser
python3 -m venv .venv
.venv/bin/pip install .
.venv/bin/playwright install chromium
```

Windows에서는 `.venv\Scripts\pip`, `.venv\Scripts\playwright`를 씁니다.

## 사용법

터미널 1에서 데몬을 켭니다.

```bash
.venv/bin/agent-browser serve
```

터미널 2에서 명령을 보냅니다.

```bash
.venv/bin/agent-browser health
.venv/bin/agent-browser open https://example.com
.venv/bin/agent-browser snapshot
.venv/bin/agent-browser open https://www.python.org
.venv/bin/agent-browser find-click "Downloads"
```

`health` 결과의 `transport`가 `direct`면 일반 컴퓨터 모드입니다.

AI 에이전트 연결:

- MCP(HTTP): `http://127.0.0.1:8765/mcp`
- MCP(stdio): `.venv/bin/python -m agent_browser.mcp_stdio`
- HTTP API: `POST /tools/<도구이름>`, `GET /tools`

도구 설명서는 기본으로 코어 18개만 광고해 요청당 토큰을 줄입니다.
전체 무료 도구 목록은 `GET /tools?set=full`로 볼 수 있습니다.

## 벤치마크

실제 작업 19개(검색, 폼 제출, 추출, 병렬 비교, 한국 사이트 7개 포함)를
세 방식으로 측정한 최종 실측입니다.

| 방식 | 성공 | 시간 | 호출 | 토큰 |
|---|---|---|---|---|
| Agent Browser v2 | 18/19 | 62.5초 | 59 | 30,467 |
| 전체 스냅샷 방식 | 17/19 | 72.9초 | 88 | 343,405 |
| 스크린샷 방식 | 17/19 | 76.0초 | 88 | 84,743 |

- 전체 스냅샷 대비 토큰 약 11.3배 절약
- 스크린샷 대비 토큰 64%, 시간 18%, 호출 33% 절약
- 한국 사이트 7개 전부 성공, 스크린샷보다 토큰 52% 적음
- 목표였던 토큰 90%·시간 60% 절약에는 못 미쳤습니다. 이유는
  [BENCHMARK.md](BENCHMARK.md)에 정직하게 기록했습니다

측정 조건: 같은 상주 브라우저와 같은 시나리오를 쓰고 전략 순서를
회전해 캐시 편향을 줄였습니다. 토큰은 에이전트가 받는 JSON을
tiktoken(cl100k_base)으로 실측했고, 스크린샷은 1280×900 해상도
기준 약 1,536토큰으로 추정했습니다. 스크린샷 방식에는 비전 모델
지연과 오클릭을 부과하지 않아 그 방식에 유리하게 측정했습니다.
우리 실패는 PyPI 봇 챌린지 1개로 세 방식 공통이며, MDN 검색은
우리만 성공했습니다. 자세한 기록은 [BENCHMARK.md](BENCHMARK.md),
경쟁 제품 비교는 [COMPARISON.md](COMPARISON.md)에 있습니다.

v2에서 좋아진 점: 코어 스키마 1,504토큰/요청, 숨은 검색 복구,
Firefox/WebKit 선택(`AB_BROWSER`), 설치 진단(`agent-browser doctor`),
선택형 초절약 모드(`AB_ULTRA_TOKENS=1`), 구조화 오류와 선택형
`AB_TOKEN` 인증. 보안은 [SECURITY.md](SECURITY.md), 문제 해결은
[TROUBLESHOOTING.md](TROUBLESHOOTING.md)를 보세요.

## 무료 / Pro 구분

이 저장소는 무료 코어입니다. 기본 브라우저 기능 60개 도구가 들어
있습니다.

| 기능 | 무료 | Pro |
|---|---|---|
| 열기·스냅샷·클릭·입력·폼·추출·탭 | ○ | ○ |
| 다운로드·업로드·관찰·배치·병렬 | ○ | ○ |
| 접근성·에뮬레이션·구조화 데이터 등 확장 도구 | ○ | ○ |
| 다중 프로필 / 세션 내보내기·가져오기 | — | ○ |
| 작업 기록 / 재생 | — | ○ |
| 작업 큐 / 예약 실행 | — | ○ |
| 도메인 정책 / 민감정보 마스킹 | — | ○ |

Pro 기능 코드는 이 저장소에 포함되어 있지 않습니다.

## 라이선스

Business Source License 1.1 계열입니다. 개인·비상업 사용은 무료이며,
상업적 판매·서비스화는 제한됩니다. 자세한 내용은 [LICENSE](LICENSE)를
보세요.

## 주의

- 로그인 세션은 로컬 프로필 폴더에 저장됩니다. 공유하지 마세요.
- 각 사이트의 이용약관을 지키는 것은 사용자 책임입니다.
- 캡차·봇 차단은 우회하지 않습니다. 감지되면 사람이 처리해야 합니다.
