# 구름픽 링크 모음 페이지 (Cloudpick Links)

포메라니안 구름이의 일상 & 실사용 강아지 꿀템을 모아 둔 **구름픽(@my.cloudpick)** 쿠팡 파트너스·네이버 쇼핑 커넥트 링크 모음 페이지입니다.

- **공개 URL**: https://cartierg8809-svg.github.io/cloudpick/
- **호스팅**: GitHub Pages (`gh-pages` 브랜치 `/` 루트, `index.html` 정적 파일 · `main` 브랜치와 같은 내용 유지)

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 단일 HTML 페이지 (CSS·JS·`ITEMS` 상품 배열 모두 인라인) |
| `assets/logo.png` | 구름픽 로고 (320×320) |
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

## 포함된 링크 (검증: 2026-12-22, 쿠팡 파트너스 `AF1051167`)

| 번호 | 상품 | 링크 |
|---|---|---|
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
