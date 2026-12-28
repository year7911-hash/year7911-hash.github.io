# year7911-hash.github.io — 1분스낵 공식 사이트

**하루 4문제 두뇌 워밍업**의 공식 웹사이트 · 개인정보처리방침 · Google AdMob `app-ads.txt` · SEO 블로그 저장소입니다.
GitHub Pages(`main` 브랜치 루트 `/`)에서 `https://year7911-hash.github.io/` 로 배포됩니다.

## 사이트 구성

| 경로 | 내용 |
|---|---|
| `/` (`index.html`) | 랜딩페이지 — 앱 소개, 4가지 게임, 난이도·점수, 스크린샷, 최신 블로그 3편, 유튜브 링크, 하단 `개인정보처리방침`·`app-ads.txt` 안내 |
| `/play/` (`play/index.html`) | 웹 체험판 — 출시용 앱 HTML과 동일(상단 `← 홈으로` 링크만 추가, AdMob 훅 스크립트 제외) |
| `/privacy.html` | 공개 개인정보처리방침 (개발자: 1분스낵 (임성필), 시행일 2026-12-28, 문의 year7911@nate.com) |
| `/app-ads.txt` | Google AdMob 앱-광고 검증 파일 — **현재 주석만 있는 placeholder** |
| `/blog/` | 블로그 목록 |
| `/blog/posts.json` | 블로그 글 메타데이터(향후 자동 발행 파이프라인이 읽는 목록) |
| `/blog/posts/*.html` | 개별 글 (첫 3편 게시) |
| `/sitemap.xml` · `/robots.txt` | 검색엔진 등록용 |
| `/assets/site.css` | 공용 스타일 (웜 옐로 `#FFF3D1` / 네이비 `#122042` / 골드 `#FFB800` / 코랄 `#FF5D3A`) |
| `/assets/og-cover.png` | 1200×630 Open Graph 대표 이미지 |
| `/assets/shots/` | 스크린샷 5장 (540×960, 앱 스토어용 원본 1080×1920에서 축소) |

## 운영 메모

- **문의 이메일**: 현재 `year7911@nate.com` 이 공개 문의처입니다. 전용 문의 이메일(예: 1분스낵 전용 주소)이 생기면 `privacy.html`의 이메일 4곳(상단 정보 상자, 제7조, 제8조, 제13조)과 Google Play Console / App Store Connect / AdMob 등록 이메일을 함께 바꾸고, 시행일·버전도 갱신하세요. (`privacy.html` 상단 HTML 주석에도 메모가 있습니다.)
- **app-ads.txt**: 애드몹 게시자 ID(`pub-…`) 발급 후 `app-ads.txt`의 TODO 주석 아래에 아래 한 줄을 추가하고 푸시하면 됩니다.
  ```
  google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0
  ```
- **스토어 개발자 웹사이트**: Google Play Console / AdMob의 개발자 웹사이트에 `https://year7911-hash.github.io/` 를 등록하면 AdMob이 이 사이트의 `/app-ads.txt`를 확인합니다.
- **개인정보처리방침 URL**: `https://year7911-hash.github.io/privacy.html`

## 새 글 추가 방법 (주 4~5회 자동 발행용)

1. `blog/posts/<slug>.html` 을 만듭니다. 기존 글(예: `morning-brain-exercises.html`)을 복사해
   - `<title>`, `meta description`, `canonical`, `og:*` 절대 URL
   - `BlogPosting` JSON-LD의 `headline`·`datePublished`·`dateModified`
   - `<h1>`·본문·관련 글 링크
   를 새 내용으로 바꿉니다. (CSS는 `/assets/site.css` 공용)
2. `blog/posts.json`의 `posts` 배열 **맨 앞**에 객체 하나를 추가합니다.
   ```json
   {
     "slug": "새-글-슬러그",
     "title": "글 제목",
     "date": "YYYY-MM-DD",
     "summary": "한두 문장 요약 (카드와 메타 설명에 쓰임)",
     "tags": ["태그1", "태그2"],
     "category": "카테고리",
     "url": "/blog/posts/새-글-슬러그.html",
     "reading_minutes": 5,
     "published": true
   }
   ```
   `updated` 값도 오늘 날짜로 바꿉니다.
3. `blog/index.html`의 카드 목록 맨 위에 새 글 카드를 추가합니다. (JSON-LD `blogPost` 배열에도 추가)
4. `index.html`의 "1분스낵 블로그" 최신 글 3편 카드도 새 글 기준으로 갱신합니다.
5. `sitemap.xml`에 새 글 `<url>`을 추가하고, `/blog/`·`/`의 `lastmod`를 오늘 날짜로 바꿉니다.
6. `git add . && git commit -m "post: <제목>" && git push` → 1~2분 뒤 GitHub Pages 자동 배포.

### 글 작성 원칙
- 과장·의학적 효능 단정 표현 금지 (예: `치매 예방`, `기억력 향상`, `집중력 개선`, `1위`)
- 끝부분에 안내 문구 유지: "가벼운 두뇌 깨우기용 캐주얼 퀴즈 게임이며, 의학적 진단·치료나 기억력·인지 기능의 향상을 보장하지 않습니다."
- 자연스러운 `/play/` 웹 체험판 링크와 `https://www.youtube.com/@1minsnack_kr` 링크 포함
- 초성 퀴즈 등 정답이 있는 글은 커밋 전에 초성 일치를 프로그램으로 검증
