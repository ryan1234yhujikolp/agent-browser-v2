# 비교 분석 — Agent Browser vs Vercel agent-browser vs Playwright MCP

2026-12-31 기준. 공개 문서와 우리 실측(BENCHMARK.md)을 근거로 작성했습니다.
과장하지 않기 위해, 직접 재지 않은 것은 재지 않았다고 적습니다.

## 한눈에 보기

| 항목 | 우리 Agent Browser (공개 v2) | Vercel agent-browser | Playwright MCP (Microsoft) |
|---|---|---|---|
| 형태 | 상주 데몬 + MCP/HTTP/CLI | Rust CLI + 백그라운드 데몬, MCP stdio | MCP 서버 (stdio/HTTP/Docker) |
| 페이지 읽기 | 압축+뷰포트+diff 의미 스냅샷, 포털 자동 축소 | 접근성 트리 스냅샷, 요소 ref(@e1) | 접근성 트리 스냅샷, 요소 ref |
| 도구 수 | 무료 코어 60개 (전체 75개) | 명령 그룹 다수 | 기본 약 25개, caps로 확장 |
| 토큰 절약 장치 | diff, 튜플 형식, find/act 한 호출, 코어 스키마 1,504토큰/요청 | compact snapshot, ref 방식 | browser_find, 변경분 표시(최근 버전) |
| 설치 | 원클릭 install.bat (Windows), 개발자용 pip | npm/Homebrew/npx, 네이티브 바이너리 | npx @playwright/mcp, Node 20+ |
| 브라우저 | Chromium 기본, Firefox/WebKit 선택(AB_BROWSER) | Chrome for Testing 기본, CDP 연결, 클라우드 제공자 연동 | Chromium/Firefox/WebKit |
| 라이선스 | BSL 계열 (개인/비상업 무료, 2029-12-31 오픈소스 전환) | Apache-2.0 | Apache-2.0 |
| 캡차 | 감지 후 사람 핸드오프, 우회 없음 | 문서상 별도 우회 기능 없음 | 우회 없음 |
| 성숙도 | 신규, 실측 중심 | GitHub 별 약 5.7만, 릴리스 다수 | GitHub 별 약 4만, Microsoft 유지보수 |

## 실측 수치 (우리 측정, 조건 명시)

실제 작업 19개(한국 사이트 7개 포함), 같은 브라우저, 같은 시나리오,
전략 순서 회전. 토큰은 에이전트가 받는 JSON을 tiktoken으로 실측,
스크린샷은 1280x900 해상도 기반 추정(약 1,536토큰/장)이며 비전 모델
지연과 오클릭은 부과하지 않아 스크린샷 방식에 유리한 조건입니다.

| 방식 | 성공 | 시간 | 호출 | 토큰 |
|---|---|---|---|---|
| 우리 도구 | 18/19 | 62.5초 | 59 | 30,467 |
| 전체 스냅샷 방식 (Playwright MCP 계열 모사) | 17/19 | 72.9초 | 88 | 343,405 |
| 스크린샷 방식 모사 | 17/19 | 76.0초 | 88 | 84,743 |

- 전체 스냅샷 방식 대비 토큰 약 11.3배 절약, 스크린샷 방식 대비
  토큰 64%, 시간 18%, 호출 33% 절약.
- 한국 사이트 7개는 7/7 성공, 토큰 16,394로 스크린샷 방식(34,349)보다 52% 적음.
- 우리 실패는 PyPI 봇 챌린지 1개로 세 방식 공통이며, MDN 검색은 우리만 성공.
- 주의: 전체 스냅샷 방식은 Playwright MCP 자체를 실행한 것이 아니라,
  행동마다 전체 접근성 스냅샷을 읽는 사용 패턴을 모사한 것입니다.
  Playwright MCP도 최근 버전에서 browser_find와 변경분 표시를 제공하므로,
  잘 쓰는 경우 차이는 이보다 좁아질 수 있습니다.
- Vercel agent-browser는 직접 설치해 같은 시나리오로 재지 않았습니다.
  compact snapshot과 ref 방식이라 토큰 구조는 우리와 비슷할 것으로
  보이나, 수치 비교는 하지 않았습니다.

## 솔직한 평가

- 우리 강점: diff와 포털 자동 축소, find/act 한 호출로 호출 수와
  토큰을 줄인 점, 한국 포털 페이지 실측, 코어 스키마 축소.
- 우리 약점: 신규 프로젝트라 생태계와 검증이 부족하고, 기본 Chromium이며 Firefox/WebKit은 선택 지원이고, 라이선스가 BSL이라 Apache-2.0인 두 제품보다 상업 사용이
  제한됩니다. 설치도 npm 한 줄인 두 제품보다 손이 더 갑니다.
- Vercel agent-browser 강점: 네이티브 바이너리, 성숙한 CLI와 스킬,
  클라우드 제공자 연동, 큰 커뮤니티.
- Playwright MCP 강점: Microsoft 유지보수, Firefox/WebKit 지원,
  테스트 생태계와의 연결, Docker 배포.

결론: 토큰과 호출 수를 줄이는 설계에서는 우리가 실측으로 앞섰지만,
성숙도, 브라우저 범위, 라이선스 자유도는 두 제품이 앞섭니다.

---

# Comparison — Agent Browser vs Vercel agent-browser vs Playwright MCP

As of 2026-12-31. Based on public documentation and our measurements
(BENCHMARK.md). Anything not measured directly is labeled as such.

## At a glance

| Item | Our Agent Browser (public v2) | Vercel agent-browser | Playwright MCP (Microsoft) |
|---|---|---|---|
| Form | Resident daemon + MCP/HTTP/CLI | Rust CLI + background daemon, MCP stdio | MCP server (stdio/HTTP/Docker) |
| Page reading | Compact + viewport + diff semantic snapshot, portal auto-reduction | Accessibility tree snapshot, element refs (@e1) | Accessibility tree snapshot, element refs |
| Tools | 60 in free core (75 total) | Many command groups | About 25 by default, caps extensions |
| Token saving | Diff, tuple format, find/act in one call, core schema 1,504 tokens/request | Compact snapshot, refs | browser_find, change listing (recent versions) |
| Install | One-click install.bat (Windows), pip for developers | npm/Homebrew/npx, native binaries | npx @playwright/mcp, Node 20+ |
| Browsers | Chromium default, Firefox/WebKit optional (AB_BROWSER) | Chrome for Testing by default, CDP attach, cloud providers | Chromium/Firefox/WebKit |
| License | BSL family (free for personal/non-commercial, open source from 2029-12-31) | Apache-2.0 | Apache-2.0 |
| CAPTCHA | Detected and handed to a human, no bypass | No bypass feature documented | No bypass |
| Maturity | New, measurement-driven | About 57k GitHub stars, many releases | About 40k GitHub stars, maintained by Microsoft |

## Measured results (our benchmark, conditions stated)

19 real tasks including 7 Korean sites, same browser, same scenarios,
strategy order rotated. Tokens measured with tiktoken on the JSON the
agent receives; screenshots estimated from 1280x900 resolution (about
1,536 tokens each), with no vision-model latency or misclicks charged,
which favors the screenshot method.

| Method | Success | Time | Calls | Tokens |
|---|---|---|---|---|
| Our tools | 18/19 | 62.5s | 59 | 30,467 |
| Full snapshot method (Playwright MCP style simulation) | 17/19 | 72.9s | 88 | 343,405 |
| Screenshot method simulation | 17/19 | 76.0s | 88 | 84,743 |

- About 11.3x fewer tokens than the full snapshot method; 64% fewer
  tokens, 18% less time, 33% fewer calls than the screenshot method.
- Korean sites: 7/7 success, 16,394 tokens, 52% fewer than screenshots (34,349).
- Our only failure was the PyPI bot challenge (all three methods);
  MDN search succeeded only with our tools.
- Note: the full snapshot method simulates the usage pattern of reading
  a full accessibility snapshot after every action; it is not Playwright
  MCP itself. Recent Playwright MCP versions offer browser_find and
  change listing, so skilled use narrows the gap.
- Vercel agent-browser was not installed and measured on the same
  scenarios. Its compact snapshot and ref design is structurally similar
  to ours, so no numeric claim is made.

## Honest assessment

- Our strengths: diff and portal auto-reduction, find/act in one call,
  measured Korean portal results, reduced core schema.
- Our weaknesses: new project with a small ecosystem, Chromium by default with optional Firefox/WebKit,
  BSL license restricts commercial use more than Apache-2.0, and
  installation takes more steps than a single npm command.
- Vercel agent-browser strengths: native binaries, mature CLI and
  skills, cloud provider integrations, large community.
- Playwright MCP strengths: Microsoft maintenance, Firefox/WebKit,
  testing ecosystem, Docker deployment.

Conclusion: on token and call reduction we lead by measurement; on
maturity, browser coverage, and license freedom, the other two lead.
