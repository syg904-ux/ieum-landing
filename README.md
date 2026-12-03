# 이음 — 서비스 소개 페이지

이음(P2P 물건 대여 중개 서비스)의 공개 소개 페이지입니다.
PG(토스페이먼츠) 가입 심사와 통신판매중개업 신고에 쓰는 홈페이지 역할을 합니다.

- 공개 주소: https://syg904-ux.github.io/ieum-landing/
- 구성: `index.html`(소개) · `terms.html`(이용약관) · `privacy.html`(개인정보처리방침) · `assets/`
- 외부 라이브러리·폰트·이미지 없이 HTML/CSS와 인라인 SVG만 씁니다. (GitHub Pages에서 그대로 동작)

## 고칠 때

1. 이 폴더에서 파일을 고치고 `git add -A && git commit -m "..." && git push` 하면 1분 안에 사이트에 반영됩니다.
2. 로컬에서 미리 보려면 폴더에서 `python3 -m http.server 8000` 을 실행하고 브라우저에서 http://localhost:8000 을 엽니다.

## 통신판매중개업 신고 후 사업자 정보 갱신 (중요)

신고가 끝나면 **`index.html`의 바닥글**에 신고번호를 추가합니다.

1. `index.html`에서 `[사업자 정보 — 갱신 위치]` 주석을 찾습니다. (파일 아래쪽, `<footer class="foot">` 안)
2. `<dl class="biz">` 안에서 `사업자등록번호` 줄 다음에 아래 두 줄을 넣습니다.

```html
<dt>통신판매중개업 신고번호</dt><dd>제2026-경기고양-0000호</dd>
```

3. 같은 정보를 `terms.html`·`privacy.html` 맨 아래 `meta` 문단에도 넣어 주세요.
4. 신고 전에는 “신고 준비 중” 같은 표기를 넣지 않습니다. (심사 시 오히려 확인 사항이 됩니다.)

## 앱 출시 후 고칠 곳

- `index.html`의 `#launch` 섹션: 스토어 뱃지 두 개(`App Store`, `Google Play`)를 실제 스토어 링크(`<a href="...">`)로 바꾸고 `준비 중` 태그와 `aria-disabled`를 지웁니다.
- 같은 섹션의 “아직 어떤 스토어에도 등록되어 있지 않아…” 문장을 지웁니다.
- 상단 `.pill`의 “출시 준비 중”을 “다운로드” 링크로 바꿉니다.
- `index.html` 첫 부분의 `canonical`·`og:url`·JSON-LD의 주소는 도메인을 바꿀 때 함께 고칩니다.

## 내용의 근거

- 수수료 10%(빌려주는 사람 부담), 보증금 환불, 파손 차감 기준, 연체·미반납, 후기 공개 방식: 앱 내 이용약관 v4 (`downloads/이음_이용약관_v4.md`)
- 개인정보 수집 항목·위탁: 앱 내 개인정보처리방침 v3 (`downloads/이음_개인정보처리방침.md`)
- 색·타이포: 앱 디자인 시스템 (`my_app/lib/brand.dart` — sky #0EA5E9, navy #0A1C2B, paper #FDFEFF)
