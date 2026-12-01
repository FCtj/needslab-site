# needslab.co.kr — 배포 전용 저장소

**https://needslab.co.kr** = 니즈랩(NeedsLab) 회사 소개 + Chang 앱 4개 (2026-12-01 통합)

| 주소 | 내용 |
|---|---|
| `/` | 회사 소개 |
| `/ko/` | Chang Korean — 라오스 · 태국 · 베트남 · 몽골 · 레바논 사람이 배우는 한국어 |
| `/ja/` · `/en/` · `/lo/` | Chang Japanese · English · Lao — 한국인이 배우는 일본어 · 영어 · 라오스어 |
| `/privacy.html` · `/delete-data.html` | 개인정보처리방침 · 데이터 삭제 안내 |

**원본은 앱 저장소 [`FCtj/chang-korean`](https://github.com/FCtj/chang-korean)** — 회사 소개는 그 저장소의 `site/needslab/`.
이 저장소의 워크플로(`.github/workflows/pages.yml`)가 그 저장소 main 을 받아 `npm run build:single · build:editions · build:needslab` 으로 만들고,
원어민 소리(`lao-audio` · `ko-audio` 브랜치)를 넣어 GitHub Pages 로 올립니다.

- 언제 배포되나: 이 저장소에 push (앱 저장소의 `node scripts/bump-needslab.mjs` 가 `APP_DEPLOY.txt` 를 올림) · Actions 에서 손으로 · 15분마다 (앱 저장소가 바뀌었을 때만)
- 예전 주소 `fctj.github.io/chang-korean` 은 앱 저장소의 Pages 가 '다리'로 남아, 그 기기의 학습 기록을 담아 여기로 넘겨 줌 (`scripts/make-bridge.mjs`)
- 도메인: 가비아 DNS `@` A 4개(185.199.108~111.153) + `www` CNAME fctj.github.io · 이 저장소 Settings → Pages → Custom domain `needslab.co.kr`
