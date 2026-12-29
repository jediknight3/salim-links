# 살림꿀템 1분컷 · 상품 링크 모음

「살림꿀템 1분컷」 숏폼에서 소개한 1만 원대 살림 꿀템의 구매 링크를 한 페이지에 모은 정적 웹페이지입니다.
GitHub Pages: https://jediknight3.github.io/salim-links/

## 구성
- `index.html` — 페이지 전체(스타일·데이터·스크립트가 한 파일에 들어 있음)
- 상품 데이터는 `index.html` 안의 `PRODUCTS` 배열(JS 객체 리스트)로 관리합니다.
- 페이지 맨 위 `가로 모음 영상` 섹션(`<section class="videos">`)은 최신 영상이 위로 오도록 제목·링크·썸네일을 `index.html`에 직접 적습니다. (제목은 유튜브 실제 제목 그대로)

## 새 상품(호수) 추가 방법
`PRODUCTS` 배열 맨 끝에 객체 하나만 추가하면 카드·검색·카테고리 필터가 자동으로 반영됩니다.

```js
{
  no: 14,
  cat: "주방",              // "주방" | "욕실" | "옷장·생활"
  tag: "",                 // 예: "가성비", "고급형" (없으면 빈 문자열)
  name: "상품명",
  price: "9,900원",
  priceNote: "",           // 예: "로켓배송" (없으면 빈 문자열)
  check: "사기 전 체크 한 줄",
  url: "https://link.coupang.com/a/..."
}
```

- 가격이 바뀌면 `price`(와 `priceNote`)를 함께 갱신하세요.

## 배포 구조
- 공개 URL: https://jediknight3.github.io/salim-links/ (HTTPS 강제 적용)
- GitHub Pages 게시 소스: `gh-pages` 브랜치 `/` — 빈 저장소에 `gh-pages` 브랜치를 처음 푸시하자 GitHub가 자동 활성화했습니다. (Pages 설정 변경 API는 현재 연결 토큰 권한으로 403이라 `main`으로 소스를 바꾸지 못했습니다.)
- `main`과 `gh-pages` 내용은 항상 같게 둡니다. 수정 후에는:

```bash
cd work/salim-links
git add -A && git commit -m "수정 내용"
git push origin main
git push origin main:gh-pages
```

- 푸시 후 1분 안팎으로 페이지에 반영됩니다.

## 고지
- 이 페이지는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.
- 영상 속 장면은 AI로 생성한 연출 컷으로 실제 상품과 다를 수 있습니다.
