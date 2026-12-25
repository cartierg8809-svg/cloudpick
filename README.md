# 구름픽 링크 모음 페이지 (Cloudpick Links)

포메라니안 구름이의 일상 & 실사용 강아지 꿀템을 모아 둔 **구름픽(@my.cloudpick)** 쿠팡 파트너스·네이버 쇼핑 커넥트 링크 모음 페이지입니다.

- **공개 URL**: https://cartierg8809-svg.github.io/cloudpick/
- **호스팅**: GitHub Pages (`gh-pages` 브랜치 `/` 루트, `index.html` 정적 파일 · `main` 브랜치와 같은 내용 유지)

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 단일 HTML 페이지 (CSS·JS·`ITEMS` 상품 배열 모두 인라인) |
| `assets/logo.png` | 구름픽 로고 (320×320) |
| `assets/item-07.jpg` | `#07` 펫트리움 쇽쏙 강아지 노즈워크 매트 제품 사진 (750×750) |
| `assets/item-06.jpg` | `#06` 리스펫랩 포우 케어 에센스 제품 사진 (쿠팡 상품 이미지) |
| `assets/item-05.jpg` | `#05` 펫토리아 롤리팝 스팀브러쉬 제품 사진 |
| `assets/item-04.jpg` | `#04` FELIV 스팀 살균 브러쉬 제품 사진 |
| `assets/item-03.png` | `#03` 넥워머 패딩 — 구름이 산책 컷 (540×960) |
| `.nojekyll` | Jekyll 빌드 생략용 빈 파일 (정적 파일 그대로 배포) |

`#02`·`#01`은 상품 실사 이미지가 없어 `#번호` 발바닥 배지로 표시합니다.

## 새 상품(#06, #07 …) 추가 방법

1. 상품 사진을 `assets/item-06.jpg`처럼 `assets/`에 넣습니다. (사진이 없으면 `image: null`)
2. `index.html`의 `<script>` 안 `ITEMS` 배열 **맨 위**에 새 항목을 추가합니다.

```js
{
  no: "06",
  title: "상품 이름",
  sub: "브랜드·옵션 (없으면 \"\")",
  desc: "한 줄 설명",
  url: "https://link.coupang.com/a/....",
  image: "assets/item-06.jpg",
  imageAlt: "상품 사진 설명",
  imageFit: "cover"   // 또는 "contain"
},
```

3. 커밋 후 `main`·`gh-pages`에 push하면 1~2분 안에 공개 페이지에 자동 반영됩니다.

```bash
git add -A && git commit -m "상품 #06 추가" && git push origin main gh-pages
```

- 맨 위 항목(index 0)에는 `NEW` 배지가 자동으로 붙고, 개수 표시(`총 N개`)도 자동 계산됩니다.

## 포함된 링크 (검증: 2026-12-25, 쿠팡 파트너스 `AF1051167`)

| 번호 | 상품 | 링크 |
|---|---|---|
| #07 | 펫트리움 쇽쏙 강아지 노즈워크 매트 (M) | https://link.coupang.com/a/jLy1HB6sF2 |
| #06 | 리스펫랩 반려동물 포우 케어 에센스 (75ml) | https://link.coupang.com/a/jIos4GQqRM |
| #05 | 펫토리아 롤리팝 스팀브러쉬 (원터치) | https://naver.me/FHOavghX |
| #04 | FELIV 스팀 살균 브러쉬 | https://link.coupang.com/a/jEV9oomC16 |
| #03 | 강아지 넥워머 패딩 | https://link.coupang.com/a/jDuOIR3rqK |
| #02 | 초강력 사선 컷팅 테이프 클리너 세트 + 리필 9p | https://link.coupang.com/a/jBAbJRY6zk |
| #01 | 탐사 실속형 배변패드 400매 | https://link.coupang.com/a/jAcsy9YrG8 |

- 하단 SNS: 유튜브 · 인스타그램 · 스레드 · 페이스북 · 틱톡 (`@my.cloudpick`)
- 하단 공식 채널 버튼:
  - 카카오톡 채널 `구름픽` — https://pf.kakao.com/_KJUDX
  - 네이버 크리에이터샵 `구름픽` — https://cshop.naver.com/my_cloudpick

> 이 페이지는 쿠팡 파트너스 및 네이버 쇼핑 커넥트 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.

## 최신 게시 현황 (2026-12-25)

가격·할인율 등 확정 금액 문구는 허브와 6개 채널 게시물 모두에서 제거하고 **"최신 가격과 혜택은 링크에서 확인하세요"**로 안내합니다.

### `#07` 펫트리움 쇽쏙 강아지 노즈워크 매트 (M) `v6` — 6개 채널 신규 게시 완료

| 채널 | 게시 URL |
|---|---|
| YouTube Shorts | https://www.youtube.com/shorts/w0ym8P7udaE |
| TikTok | https://www.tiktok.com/@my.cloudpick/video/7723213504160779540 |
| Instagram Reels | https://www.instagram.com/reel/DhXwpR7sADa/ |
| Threads 1/2 | https://www.threads.com/@my.cloudpick/post/DhXw28nEreD |
| Threads 고정 답글 2/2 | https://www.threads.com/@my.cloudpick/post/DhXw-a2Et1W |
| Facebook Reels | https://www.facebook.com/reel/2436929620179928 |
| 카카오톡 채널 카드형 소식 | https://pf.kakao.com/_KJUDX/contents/posts/115744011 |

- `#07` 쿠팡 파트너스 링크 `https://link.coupang.com/a/jLy1HB6sF2` → 상품 `8284668641` · `itemId=15533122810` · `lptag=AF1051167` 확인
- 증빙: `deliverables/2026-12-25-07-펫트리움-업로드결과/README.md`

### `#05` 펫토리아 롤리팝 스팀브러쉬 `v7` — 6개 채널 교체 완료

| 채널 | 게시 URL |
|---|---|
| YouTube Shorts | https://www.youtube.com/shorts/NyRKXyL3910 |
| TikTok | https://www.tiktok.com/@my.cloudpick/video/7722461540611394836 |
| Instagram Reels | https://www.instagram.com/reel/DhSipyxs-GQ/ |
| Threads 1/2 | https://www.threads.com/@my.cloudpick/post/DhSi3cQEqnG |
| Threads 고정 답글 2/2 | https://www.threads.com/@my.cloudpick/post/DhSi8FIEaMA |
| Facebook Reels | https://www.facebook.com/reel/1074480792339851 |
| 카카오톡 채널 카드형 소식 | https://pf.kakao.com/_KJUDX/contents/posts/115718865 |

### `#06` 리스펫랩 포우 케어 에센스 `v2` — 6개 채널 신규 게시 완료

| 채널 | 게시 URL |
|---|---|
| YouTube Shorts | https://www.youtube.com/shorts/oJ2NY3JWUX4 |
| TikTok | https://www.tiktok.com/@my.cloudpick/video/7722445945425743124 |
| Instagram Reels | https://www.instagram.com/reel/DhScODPMrVn/ |
| Threads 1/2 | https://www.threads.com/@my.cloudpick/post/DhScaF0kmBx |
| Threads 고정 답글 2/2 | https://www.threads.com/@my.cloudpick/post/DhSceCMFn3s |
| Facebook Reels | https://www.facebook.com/reel/1971805593784054 |
| 카카오톡 채널 카드형 소식 | https://pf.kakao.com/_KJUDX/contents/posts/115718341 |

- `#06` 쿠팡 파트너스 링크 `https://link.coupang.com/a/jIos4GQqRM` → 상품 `6942733587` · `lptag=AF1051167` 확인
- 증빙: `deliverables/2026-12-23-05-v7-교체-업로드/README.md` · `deliverables/2026-12-23-06-리스펫랩-v2-업로드/README.md`
