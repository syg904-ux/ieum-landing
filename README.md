# 이음 — 서비스 소개 페이지

이음(동네 직거래 물건 대여 무료 중개 서비스)의 공개 소개 페이지입니다.
스토어 심사와 사업자 정보 안내에 쓰는 공개 홈페이지 역할을 합니다.

- 공개 주소: https://syg904-ux.github.io/ieum-landing/
- 구성: `index.html`(소개) · `terms.html`(이용약관) · `privacy.html`(개인정보처리방침) · `delete-account.html`(계정 삭제 안내) · `assets/`
- 외부 라이브러리·폰트·이미지 없이 HTML/CSS와 인라인 SVG만 씁니다. (GitHub Pages에서 그대로 동작)

## 고칠 때

1. 이 폴더에서 파일을 고치고 `git add -A && git commit -m "..." && git push` 하면 1분 안에 사이트에 반영됩니다.
2. 로컬에서 미리 보려면 폴더에서 `python3 -m http.server 8000` 을 실행하고 브라우저에서 http://localhost:8000 을 엽니다.
3. `assets/style.css`를 고치면 모든 HTML의 `assets/style.css?v=...` 숫자를 함께 올려 캐시를 갱신합니다.

## 통신판매중개업 신고 후 사업자 정보 갱신 (중요)

신고가 끝나면 **`index.html`의 바닥글**에 신고번호를 추가합니다.

1. `index.html`에서 `[사업자 정보 — 갱신 위치]` 주석을 찾습니다. (파일 아래쪽, `<footer class="foot">` 안)
2. `<dl class="biz">` 안에서 `사업자등록번호` 줄 다음에 아래 두 줄을 넣습니다.

```html
<dt>통신판매중개업 신고번호</dt><dd>제2026-경기고양-0000호</dd>
```

3. 같은 정보를 `terms.html`·`privacy.html`·`delete-account.html` 맨 아래 `meta` 문단에도 넣어 주세요.
4. 신고 전에는 “신고 준비 중” 같은 표기를 넣지 않습니다. (심사 시 오히려 확인 사항이 됩니다.)

## 앱 출시 후 고칠 곳

- `index.html`의 `#launch` 섹션: 스토어 뱃지 두 개(`App Store`, `Google Play`)를 실제 스토어 링크(`<a href="...">`)로 바꾸고 `준비 중` 태그와 `aria-disabled`를 지웁니다.
- 같은 섹션의 “아직 어떤 스토어에도 등록되어 있지 않아…” 문장을 지웁니다.
- 상단 `.pill`의 “출시 준비 중”을 “다운로드” 링크로 바꿉니다.
- `index.html` 첫 부분의 `canonical`·`og:url`·JSON-LD의 주소는 도메인을 바꿀 때 함께 고칩니다.

## 내용의 근거

- 동네 직거래 무료 중개(수수료 0원, 앱 안 결제·보관 없음, QR 인도 확인, 신고·차단, 연체·미반납, 후기 공개 방식): 앱 내 이용약관 v8 (`my_app/lib/terms.dart`, `v8-2026-12-21`)
- 개인정보 수집 항목·위탁(솔라피(주) 문자 발송 등): 앱 내 개인정보처리방침 v7 (`my_app/lib/privacy.dart`, `v7-2026-12-21`)
- 계정 삭제 방법과 보관 기록: `delete-account.html` (앱 `delete-account` Edge Function·개인정보처리방침 기준)
- 색·타이포: 앱 디자인 시스템 (`my_app/lib/brand.dart` — sky #0EA5E9, navy #0A1C2B, paper #FDFEFF)

## 자주 고치는 곳

- **출시 시기** — `index.html` 히어로 사실 항목·`#launch` 섹션·FAQ, `meta description`. 현재 “2026년 12월 출시 예정”.
- **연락처** — 전화 `+82 10-9874-4644`, 이메일 `syg9044@gmail.com`. 바꿀 때 `index.html` 바닥글과 `#launch` 카드, `terms.html`·`privacy.html`·`delete-account.html` 하단을 함께 고칩니다.
- **취소·정산 규정** — `index.html`의 `#refund` 섹션과 `terms.html` 2·3·5조.
- **약관·방침 버전** — `terms.dart`의 `termsVersion`, `privacy.dart`의 `privacyVersion`과 세 HTML의 표기를 함께 맞춥니다.

## 대금·결제 표현 (중요 — 고칠 때 주의)

이음은 **회원 간 직거래(현금·개인 계좌이체)를 연결하는 무료 중개 플랫폼**이며, 앱 안에서 대여료·보증금을 **결제·보관하지 않습니다**.
그래서 페이지 어디에도 “이음이 결제를 받거나 대금을 보관한다”, “수수료 10%”, “PG가 보관·정산한다”, “택배 거래” 같은 문구를 쓰면 안 됩니다(앱 약관 v8과 충돌).
현재 문구는 모두 “앱 안에서 대여료·보증금을 결제·보관하지 않습니다 / 당사자끼리 현금이나 개인 계좌이체로 직접 주고받습니다”로 되어 있습니다.
