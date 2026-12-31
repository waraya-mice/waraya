# (주)와라야 WARAYA — 회사소개 홈페이지

`2026 회사소개서(최종합본)_kor` PDF(14페이지)를 바탕으로 만든 **정적 회사소개 웹사이트**입니다.
`index.html` 한 파일(스타일·스크립트 인라인)과 이미지 폴더 `assets/`만으로 동작하며, 외부 CDN·서버 없이 **로컬에서도, GitHub Pages에서도** 그대로 열립니다.

- 브랜드 톤: 화이트(`#FFFFFF`)·뉴트럴 쿨그레이(`#F8F9FB`) 캔버스와 딥 차콜(`#18181B`) 타이포가 90%, **WARAYA 퍼즐 로고에서 직접 샘플링한 6색**은 포인트로만 10% 절제 사용
- 포함 섹션: 히어로 → 회사소개(사업분야·조직도) → 파트너십 → 수행실적 대시보드 → 대표 수행실적 5개 탭 갤러리 → 핵심역량 6카드(3D 플립) → 문의하기 → 푸터

---

## 1. 폴더 구성

```
waraya-site/
├── index.html                 ← 페이지 전체 (CSS·JS 모두 이 파일 안)
├── README.md                  ← 이 설명서
└── assets/
    ├── logo-waraya.png        WARAYA 풀컬러 로고 (투명 배경, PDF 2p 헤더에서 추출·4배 확대)
    ├── favicon.ico · favicon-32.png · favicon-48.png · favicon-64.png
    ├── apple-touch-icon.png   홈 화면 아이콘 (로고 앞 글자 WA)
    ├── og-cover.jpg           링크 공유 미리보기 이미지 1200×630
    ├── cta-collage.jpg        문의하기 섹션 배경 콜라주 (PDF 13p 콜라주 타일에서 문구를 제외하고 재구성)
    ├── partner-01 … 12-*.png  파트너사 로고 12개 (PDF 4p)
    └── case-{medical|corporate|scientific|public|webinar}-1…6.jpg
                               대표 수행실적 사진 30장 (PDF 6~10p, 분류별 6장)
```

- 모든 경로는 `assets/...` **상대경로**라 `https://아이디.github.io/저장소이름/` 같은 하위 주소에서도 깨지지 않습니다.
- 외부 폰트·스크립트·이미지를 불러오지 않습니다. 인터넷 없이 `index.html`을 더블클릭해도 그대로 보입니다.
- 전체 용량은 약 5.6MB입니다(사진 30장 + 로고 + 아이콘).

---

## 2. 내 컴퓨터에서 먼저 보기

`index.html`을 더블클릭하면 브라우저에서 바로 열립니다.
메뉴 이동·탭·사진 확대·카드 뒤집기까지 모두 동작합니다.

---

## 3. GitHub Pages에 올리기 (3단계)

> 이 폴더는 **로컬 산출물**입니다. 어느 GitHub 계정에도 자동으로 올라가 있지 않습니다. 아래 순서대로 직접 올려 주세요.

### 1단계 — 빈 저장소 만들기
1. GitHub 오른쪽 위 **+** → **New repository**
2. **Repository name** 입력 (예: `waraya-homepage`)
3. 공개 범위 **Public** 선택 (무료 계정에서 Pages를 쓰려면 Public)
4. README·.gitignore·license는 체크하지 말고 **Create repository**

### 2단계 — 파일 올리기
**방법 A · 웹에서 끌어다 놓기 (가장 쉬움)**
1. 새 저장소 화면의 **uploading an existing file** 클릭
2. 이 폴더(`waraya-site`) 안의 **`index.html`, `README.md`, `assets` 폴더**를 통째로 끌어다 놓기
   - `assets` 폴더째 넣어야 이미지 경로가 맞습니다. 파일만 꺼내지 마세요.
3. **Commit changes**

**방법 B · 명령어로 올리기**
```bash
cd waraya-site
git init
git add .
git commit -m "와라야 회사소개 홈페이지"
git branch -M main
git remote add origin https://github.com/<내 깃허브 아이디>/<저장소 이름>.git
git push -u origin main
```

### 3단계 — Pages 켜기
1. 저장소 **Settings → Pages**
2. **Source**: `Deploy from a branch` / **Branch**: `main` · `/ (root)` → **Save**
3. 1~2분 뒤 **Visit site** → `https://<아이디>.github.io/<저장소 이름>/`

배포 후 `index.html` `<head>`의 미리보기 이미지 주소를 **전체 주소**로 바꿔 두면 공유 미리보기가 어디서나 잘 나옵니다.
```html
<meta property="og:image" content="https://<아이디>.github.io/<저장소 이름>/assets/og-cover.jpg">
```

---

## 4. 문의하기 연락처 — `CONFIG` 한 곳만 고치기

`index.html` 맨 아래 `<script>`의 첫 부분입니다. **PDF에 연락처 정보가 없어 지어내지 않고 비워 두었습니다.**
비워 둔 항목은 자동으로 점선 **`준비 중`** 배지로 표시됩니다.

```js
const CONFIG = {
  email:     "",   // 예: "hello@waraya.co.kr"
  phone:     "",   // 예: "02-0000-0000"
  address:   "",   // 예: "서울특별시 성동구 ..."
  website:   "",   // 예: "https://www.waraya.co.kr"
  instagram: "",   // 예: "https://www.instagram.com/waraya"

  showStaffNames: true   // 조직도 직원 실명 표시 (아래 5번 체크리스트 참고)
};
```

| 항목 | 채우면 이렇게 바뀝니다 |
| --- | --- |
| `email` | `mailto:` 링크 버튼 (누르면 메일 앱이 열림) |
| `phone` | `tel:` 링크 버튼 (휴대폰에서 누르면 전화 연결) |
| `address` | 주소 버튼 — 누르면 네이버 지도 검색으로 이동 (새 탭) |
| `website` | 웹사이트 버튼 (새 탭) |
| `instagram` | 인스타그램 버튼 (새 탭) |

- 한 항목 채우면 그 칩의 `준비 중` 배지가 사라지고 클릭 가능한 버튼이 됩니다.
- 주소는 `http://` 또는 `https://`로 시작하는 전체 주소를 넣으세요.
- 값은 큰따옴표 안에 넣고, 쉼표(`,`)를 지우지 마세요.

---

## 5. 공개 배포 전 체크리스트 (꼭 확인해 주세요)

| # | 확인할 것 | 현재 상태 | 어떻게 바꾸나 |
| --- | --- | --- | --- |
| 1 | **직원 실명 공개** — 조직도에 대표·임직원 11명 실명이 들어 있습니다(최성헌 본인 포함). 2026 회사소개서 원문에 오현호 매니저를 더한 구성이지만, 외부 공개 전 회사·동료 동의가 필요합니다. | 이름 표시됨 | `CONFIG.showStaffNames: false` → 이름이 흐려지고 직급·역할만 보입니다. (아예 빼려면 `index.html`의 `<!-- 조직도 -->` 블록 삭제) |
| 2 | **파트너사 로고 12개**(한림제약·안국약품·Samil·부광약품·Yuyu·Arthrex·GALDERMA·CANDELA·CYNOSURE LUTRONIC·ZP LAB·KERI·해양수산부) — 고객사 로고를 홈페이지에 쓰는 것은 보통 사전 허락이 필요합니다. | 그대로 사용 | 로고를 빼려면 `DATA.partners`에서 해당 줄을 삭제 |
| 3 | **연락처** — 이메일·전화·주소·웹사이트·인스타그램이 모두 `준비 중` | 비어 있음 | 위 4번 `CONFIG` 채우기 |
| 4 | **사진 속 인물·브랜드** — 행사 사진 30장에 참석자 얼굴과 고객사 브랜드(SCULPTRA, GALDERMA, Arthrex 등)가 그대로 나옵니다. PDF와 동일합니다. | 그대로 사용 | 필요 없는 사진은 `DATA.cases[].photos`에서 파일명 삭제 |
| 5 | **로고 이미지 해상도** — 로고는 PDF 2페이지 우상단 로고(235×78px)를 4배 확대해 만든 것이라 큰 화면에서 아주 약간 부드럽습니다. | — | 회사에 로고 원본(AI/SVG/PNG)이 있으면 `assets/logo-waraya.png`를 같은 이름으로 교체하면 끝 |
| 6 | **수치 확인(원본 PDF와의 차이)** — ① PDF 5페이지 도넛은 숙박형 비중을 `45%`로 적었지만 실제 `93 ÷ 219 = 42.5%`입니다. 웹사이트는 **42.5%**로 표기했습니다. ② PDF 3페이지 직급 표기가 `Senior Accountant Executive`로 되어 있으나 일반 표기인 **`Senior Account Executive`**로 고쳐 넣었습니다. | 웹사이트는 정확한 값 사용 | PDF 원문 표기가 맞다면 `index.html`에서 `42.5` → `45`, `Senior Account Executive` → `Senior Accountant Executive`로 바꾸면 됩니다 |
| 7 | **의료 심포지엄 사진 화질** — 이 페이지의 사진 6장(`case-medical-*.jpg`)은 PDF 6페이지가 다른 페이지보다 낮은 해상도(1673×940)로 들어 있어 원본이 568×~380px로 작습니다. 확대 화면에서 조금 흐릿합니다. | 그대로 사용 | 원본 사진이 있으면 같은 이름으로 교체 (권장 비율 3:2, 폭 1200px 이상) |

---

## 6. 내용·데이터 고치기

모든 반복 콘텐츠는 `index.html`의 `DATA` 객체 하나에서 생성됩니다.

| 바꾸고 싶은 것 | 위치 |
| --- | --- |
| 연도별 운영행사 수(39·50·73·57) | `DATA.years` |
| 유형별 실적(숙박 93·학술 63·당일 35·웨비나 18·기업 8·정부 2)과 연도별 값 | `DATA.types[].value`, `DATA.types[].byYear`, 색은 `colorHex` |
| 상단 KPI 5개 (219·93·13,029·1,663·64) | `DATA.kpis` (숫자·단위·설명·색) |
| 파트너 12곳 | `DATA.partners` (파일명·표시 이름) |
| 대표 수행실적 5개 탭 | `DATA.cases` (한글/영문 제목, 개요, `scope`, `venue`, 사진 6장) |
| 핵심역량 6카드(앞면 한 줄·뒷면 3항목·요약) | `DATA.why` (`line`=앞면 한 줄, `items`=뒷면 3줄, `summary`=요약 문구) |
| 색상 | `<style>` 맨 위 `:root` 변수 (`--pink`, `--orange`, `--blue`, `--purple`, `--yellow`, `--gray`) |
| 회사소개 문구·사업분야·조직도 | `index.html`의 `<!-- ============ ABOUT ============ -->` 아래 정적 HTML |

> 차트·표·합계는 `DATA`에서 자동 계산됩니다. `DATA.types` 합계를 바꾸면 도넛·표 합계도 함께 바뀝니다.

---

## 7. 브랜드 컬러 (PDF 로고에서 픽셀 샘플링)

`WARAYA` 로고의 글자별 실제 색상입니다. (PDF 2페이지 헤더 로고 원본 픽셀에서 추출)
화면의 90%는 화이트·뉴트럴 쿨그레이(`#F8F9FB`)·딥 차콜(`#18181B` / `#52525B`)·얇은 뉴트럴 보더(`#E4E4E7`)로 두고, 아래 로고 6색은 10% 포인트로만 씁니다.

| 역할 | 색 | HEX | 쓰인 곳 |
| --- | --- | --- | --- |
| 핑크 (W) | 로즈 마젠타 | `#E01490` | 히어로 5색 라인·배지 도트·KPI 점·대표실적 활성 탭 점·플립 카드 뒷면 강조 |
| 오렌지 (A) | 비비드 오렌지 | `#FC6800` | 히어로 5색 라인·KPI 점·사업분야 상단 라인·플립 카드 뒷면 강조 |
| 블루 (R) | 딥 블루 | `#0072C8` | 히어로 5색 라인·연도별 막대 2025 피크·사업분야 상단 라인·플립 카드 뒷면 강조 |
| 퍼플 (A) | 바이올렛 퍼플 | `#88309C` | 히어로 5색 라인·KPI 점·플립 카드 뒷면 강조 |
| 옐로우 (Y) | 선 옐로우 | `#FADE12` | 히어로 5색 라인·플립 카드 뒷면 강조 |
| 그레이 (A) | 뉴트럴 그레이 | `#909090` | 06 Hospitality 상단 라인·플립 카드 강조 |
| 뮤트 차트 6색 | 도넛·표 전용 | `#3E73A8` `#7A4E9E` `#D9793F` `#D6B43C` `#BE3D7E` `#9A9AA3` | 유형별 도넛 차트·범례·표 유형 점 (`DATA.types[].colorHex`) |
| 파스텔 5색 | 표지 라인 샘플 | `#FCE0EC` `#FCC488` `#A4C4E4` `#AC90BC` `#FCECA8` (+`#E4E4E7`) | 현재 미사용 — 시그니처 라인은 로고 6색 슬림 라인으로 대체 |

- 밝은 옐로우는 흰 배경 글자에는 쓰지 않습니다(가독성).
- 시그니처 5색 라인: 히어로 상·하단 3px, 조직도 상단 2px, 푸터 3px, 헤더 진행 바 2px.
- 연도별 막대: 2023·2024·2026 슬레이트(`#64748B`) / 2025 피크만 로고 블루.

---

## 8. 이미지 추출 출처 (PDF 페이지별)

| 파일 | 출처 |
| --- | --- |
| `logo-waraya.png` | 2p 우상단 WARAYA 풀컬러 로고 → 흰 배경 투명 처리 + 4배 Lanczos 확대·샤프닝 |
| `favicon-*`, `apple-touch-icon.png` | 같은 로고의 앞 글자 `WA` 부분 |
| `partner-01…12` | 4p 파트너 로고 카드 12개 각각 잘라 여백 제거 |
| `case-medical-1…6` | 6p (제약·의료 심포지엄) — 6장 |
| `case-corporate-1…6` | 7p (기업 미팅 & POA) — 6장 |
| `case-scientific-1…6` | 8p (학회 및 학술대회) — 6장 |
| `case-public-1…6` | 9p (공공·소비자 프로그램) — 6장 |
| `case-webinar-1…6` | 10p (웨비나 & 하이브리드) — 6장 |
| `cta-collage.jpg` | 13p 콜라주 페이지에서 문구가 없는 타일 8개만 잘라 새 콜라주로 재구성 (문구는 HTML로) |
| `og-cover.jpg` | 로고 + PDF 문구로 새로 조판 (1200×630) |

- 사진 순서는 각 페이지의 **가운데 큰 사진 → 좌상 → 우상 → 가운데 아래 → 좌하 → 우하** 순입니다.
- PDF 페이지가 이미지 한 장으로 된 문서라 텍스트 추출 대신 원본 페이지 이미지에서 영역을 정밀 크롭했습니다.

---

## 9. 인터랙션 정리

- **헤더**: 스크롤 글래스 헤더 + 2px 5색 진행 바 + 섹션별 스크롤 스파이(활성 메뉴 차콜 텍스트 + 2px 언더라인)
- **히어로**: 3px 5색 라인 스윕 등장, 뉴트럴 그레이 메시 배경, 로고 워터마크 부유, 사진 카드 3장 플로팅
- **수행실적**: KPI 카운트업(219·93·13,029·1,663·64), 연도별 막대 성장 애니메이션, 도넛 드로잉 + 호버 시 중앙 라벨 변경, 반응형 표(모바일 가로 스크롤·첫 열 고정)
- **대표 수행실적**: 5개 탭(슬라이딩 pill + 패널 페이드), 사진 호버 줌, 라이트박스(←/→ 이동, Esc 닫기, 배경 클릭 닫기, 포커스 트랩)
- **핵심역량**: 6장 3D 플립 카드 — 클릭·탭·Enter/Space로 회전, `aria-pressed` 반영
- **공통**: `IntersectionObserver` 스태거드 등장, `prefers-reduced-motion: reduce` 대응(모션 최소화·숫자 즉시 표기)
- **접근성**: 시맨틱 헤딩 구조, 탭 `role=tablist/tab`, 라이트박스 `role=dialog aria-modal`, 키보드 포커스 링

---

## 10. 검수 결과 (Playwright, Chromium)

- 콘솔 에러 0 · 경고 0 · `pageerror` 0 · 실패 요청 0
- 깨진 이미지 0 (스크롤 후 lazy 이미지 포함), 가로 스크롤 0 (1440px · 390px)
- 탭 전환 시 사진 6장 정상 로드, 라이트박스 열기/이동/닫기 정상, 플립 카드 클릭·Enter 토글 정상, 6개 섹션 스크롤 스파이 정상
- `CONFIG`에 값을 채운 상태(연락처 버튼 5개 생성 + 실명 숨김 클래스) 별도 확인
- 캡처: `work/waraya-site-preview/` — `desktop_hero_v2.png`, `desktop_stats_v2.png`, `desktop_cases_v2.png`, `desktop_flipped_v2.png`, `mobile_hero_v2.png`, `desktop_full.png` 외 (톤다운 이전 원본은 `index.before-tonedown.html`)

---

© 2027 (주)와라야 WARAYA · 본 페이지의 모든 수치는 (주)와라야 2026 회사소개서를 기준으로 합니다.
