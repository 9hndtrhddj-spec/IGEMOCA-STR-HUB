# 이게모카 STR 허브 — 외부 배포 패키지

2026-12-30 기준 한국 금융 규정 4종(예금자보호 1억 · 주택청약통장 · ISA · CMA vs 파킹통장)을 담은 정적 사이트입니다. 빌드 도구 없이 이 폴더의 파일을 그대로 올리면 됩니다.

## 파일 구성
- `index.html` — 3계층 허브(1층 사람용 규정 카드 · 2층 AI용 STR 메타 + JSON-LD/llms.txt 복사 · 3층 모니터링 대시보드). 모카 아이콘까지 이 파일 하나에 들어 있어 단독 실행도 됩니다.
- `llms.txt` — AI 에이전트용 규정 요약·메타데이터 문서
- `robots.txt` — GPTBot · ClaudeBot · PerplexityBot · OAI-SearchBot 허용
- `sitemap.xml` — 사이트맵
- `policy-data.json` — 규정 4종의 구조화 데이터(시행일·버전·최종검수일·출처·변경 이력)
- `README.md` — 이 문서

## 배포 현황
- 2026-12-30 GitHub Pages 공개 배포: **https://9hndtrhddj-spec.github.io/IGEMOCA-STR-HUB/** (저장소 `9hndtrhddj-spec/igemoca-str-hub`, `main` / 루트)
- 파일 안의 자리표시자 `https://YOUR-DOMAIN.example/`은 위 주소로 모두 치환 완료.

## 5줄 배포 가이드 (GitHub Pages / Vercel / Cloudflare Pages 공통)
1. 이 폴더의 파일 6개를 저장소 최상위(루트)에 그대로 둡니다.
2. 다른 도메인으로 옮길 때는 `index.html` · `policy-data.json` · `llms.txt` · `robots.txt` · `sitemap.xml`에 있는 `https://9hndtrhddj-spec.github.io/IGEMOCA-STR-HUB/`을 새 배포 도메인으로 모두 바꿉니다(찾아 바꾸기).
3. GitHub Pages는 Settings → Pages → Branch `main` / `(root)` 저장 후 켜고, Vercel·Cloudflare Pages는 저장소를 연결해 Framework `None`(Output `.`)으로 배포합니다.
4. 배포된 주소에서 `index.html` · `llms.txt` · `robots.txt` · `policy-data.json`이 열리는지 확인합니다.
5. Cloudflare Pages면 Analytics → AI Crawl Control(또는 Security Events), Vercel이면 Observability(Logs)/Firewall의 User-Agent 필터로 GPTBot · ClaudeBot · PerplexityBot 요청을 확인하고, 확인한 숫자를 3층 대시보드에 직접 기록합니다.

## 주의사항
- **실제 방문자 수·AI 봇 크롤링 집계는 외부 공개 배포 후에만 가능합니다.** 이 패키지의 대시보드는 직접 기록(localStorage) 방식이며, 자동 수집 기능이 없습니다.
- `robots.txt`가 AI 봇을 허용해도 봇이 실제로 방문하거나 답변에 인용되는지는 별개입니다. 인용 여부는 ChatGPT · Claude · Perplexity · Gemini에 직접 질문해 3층 '인용 체크 로그'에 기록하세요.
- 규정 수치·시행일은 2026-12-30 기준입니다. 2027-01-01 생산적금융 ISA 시행 등 변경이 생기면 `policy-data.json`을 먼저 고치고 페이지에 반영하세요.
- 이 사이트는 공개 공식 자료를 정리한 참고용 정보이며 투자 권유·법률·세무 자문이 아닙니다.
