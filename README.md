# tarotoo — 업메리 타로 부업 시작 가이드

`https://tarotoo.netlify.app/` (무료 배포본 · 업메리 · 타로 퀸퀸) 의 GitHub 소스입니다.

## 구성

- `index.html` — 단일 페이지 (인라인 CSS/JS)
- `assets/` — 후기·수익 인증 이미지(webp/jpg)와 상단 VSL(`ayoung-vsl-nofee.mp4`, `vsl-poster.jpg`). 원본 페이지에 base64로 박혀 있던 이미지를 파일로 분리했습니다.
- `_headers` — Netlify 캐시 헤더
- `robots.txt`, `sitemap.xml` — 검색 색인용

## 로컬 확인

```bash
python3 -m http.server 8000
# http://localhost:8000/
```

## Netlify 연결

기존 `tarotoo.netlify.app`은 Netlify Drop 배포본입니다. GitHub(`tjdals021577-netizen/tarotoo`)에 푸시한 뒤 Netlify에서 연결:

1. Netlify → 해당 사이트 → **Site configuration → Build & deploy → Link repository** → `tjdals021577-netizen/tarotoo` 선택 (또는 **Add new site → Import an existing project**로 새 사이트 생성)
2. Branch: `main` / Build command: 비움 / Publish directory: `.`
3. 연결되면 이후 `main`에 푸시할 때마다 자동 배포됩니다.

## 2026-12-16 업데이트

- 상단(커버 바로 아래)에 전아영 강사 VSL 추가 — `queen` 랜딩과 동일한 플레이어·포스터 v3·3분 38초 배지·GA4 시청률 이벤트(`vsl_play/25/50/75/complete`). 수강료 언급 구간(3:04~3:12)을 잘라낸 `ayoung-vsl-nofee.mp4`(218.04초, 576×1024, 19.4MB) 사용
- VSL이 화면에 보일 때 하단 고정 CTA·목차 버튼이 영상을 가리지 않도록 자동 숨김

- 브랜딩을 당근 랜딩(`queen`)과 통일: 업메리 / 아영 멘토 / 타로 퀸퀸
- 핵심 수치·카피 정렬: `20분 상담 3만 원`, `하루 40분이면 월 150만 원`, `만신2 정석 78장 리딩`, `1:1 무제한 · 결제 후 피드백 계속`
- `10월 수강생` 후기 4건 → 11~12월 실제 카톡 후기로 교체 (12.14 알바 시급 vs 40분 7만원 / 12.14~15 3만원 입금 3건 / 12.05 조작 의심 후 첫 3만원 / 11.20~24 육아맘 하루 13만원)
- 하단 수익 기록·2주 실행표 후기·단가 섹션 이미지도 최신(11~12월)으로 교체
- CTA 링크를 현재 당근 랜딩(`https://queen-tarot.netlify.app`)과 카카오채널(`https://pf.kakao.com/_lvxedX/chat`)로 정리
