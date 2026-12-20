# 한국파크골프교육협회 소개 홈페이지 (2026-12 개편)

화순 파크골프 입문 강습·협회 소개용 원페이지 웹사이트입니다. 파일 하나(`index.html`)로 되어 있어 브라우저로 열면 바로 보입니다. 외부 라이브러리나 웹폰트 없이 순수 HTML/CSS/JS로 만들었습니다.

- `index.html` — 홈페이지 본문
- `favicon.svg` — 사이트 아이콘 (한국파크 앱과 같은 아이콘)
- `images/logo.png` — `(사)한국파크골프교육협회` 공식 엠블럼 (핫핑크 배경을 투명 처리, 512×506) — 상단 헤더·협회 소개에 사용
- `images/parkgolf-course.jpg` — 파크골프장 전경 파노라마 (1400×446)
- `images/parkgolf-group.jpg` — 회원 손하트 단체 사진 (1000×1333)
- `images/parkgolf-tee-7.jpg` — 7번 홀 티샷 (1000×1333)
- `images/parkgolf-autumn.jpg` — 가을 단풍 구장 풍경 (1000×1333)
- `images/parkgolf-swing.jpg` — 어드레스 자세 (1000×1333)
- `images/parkgolf-round-1.jpg` — 회원 라운딩 (가로, 1200×560)
- `images/parkgolf-round-2.jpg`, `images/parkgolf-round-3.jpg` — 회원 라운딩 (1000×1333)
- `images/parkgolf-classroom.jpg` — 2층 협회 교육실 실내 강습 (가로, 1200×560 — 그리드 아래 전체 폭 사진)
- `images/parkgolf-classroom-2.jpg` — 2층 협회 교육실 강의 풍경 두 번째 컷 (가로, 1200×560 — 화보집용 추가 사진)
- `images/parkgolf-mountain.jpg` — 산과 소나무가 감싼 구장 (세로, 900×1200 — 화보집용 추가 사진)
- `images/parkgolf-autumn-walk.jpg` — 단풍길을 따라 다음 홀로 이동하는 회원들 (세로, 900×1200 — 화보집용 추가 사진)
- `images/parkgolf-fighting.jpg` — 햇살 아래 광장에 모인 회원 단체 사진 (세로, 900×1200 — 화보집용 추가 사진)
- `images/book-cover.jpg` — 협회 교재 **『파크골프 지도사 핵심가이드』**(지도사·심판 1·2급 자격과정 교재) 표지 사진 (세로, 840×1214 — 사용자 촬영 사진에서 표지만 잘라내어 보정, 입문 가이드 교재 안내 배너에 사용)
- `photobook/index.html` — **협회 화보집(웹)** — 한 장씩 넘겨 보는 디지털 화보 (14쪽, 좌우 버튼·스와이프·휠·키보드 ←/→, 목차, PDF 버튼)
- `photobook/한국파크골프교육협회_화보집.pdf` — 인쇄·카톡 공유용 PDF 화보집 (A4 가로 297×210mm, 14쪽, 약 4.6MB)
- `photobook/print.html` — 위 PDF를 만든 인쇄용 원본 (Chromium `page.pdf()`로 생성)
- `photobook/preview.png`, `photobook/preview_mobile.png` — 화보집 첫 화면(표지) 미리보기 (작업 폴더 보관용, 배포 제외)
- `preview.png` — PC 화면 전체 미리보기 (1280px 폭)
- `preview_mobile.png` — 휴대폰 화면 전체 미리보기 (390px 폭)
- 배포 위치: `https://cleaner-hk-maker.github.io/hanguk-parkgolf/` (저장소 `cleaner-hk-maker/hanguk-parkgolf`의 `gh-pages` 브랜치)
- 화보집 주소: `https://cleaner-hk-maker.github.io/hanguk-parkgolf/photobook/`
- 화보집 PDF: `https://cleaner-hk-maker.github.io/hanguk-parkgolf/photobook/한국파크골프교육협회_화보집.pdf`

## 디자인 기준

- **배경**: 흰색(`#FFFFFF`) 중심, 아주 옅은 보라·연두 그라데이션만 포인트로 사용
- **메인 색**: 보라 `#6D28D9` (진한 글자 `#3B0764`, 보조 `#5B21B6`)
- **포인트 색**: 연두 `#84CC16` / `#A3E635` — 섹션 배지, 번호 원, 따옴표, 밑줄, 작은 점에만 조금씩
- **글자**: PC 기준 18px, 휴대폰 기준 17px 이상 · 본문 굵기 500~700, 제목 800~900
- **문구**: 처음 보는 초보자도 바로 이해할 수 있게 짧고 쉬운 말로 작성

## 화면 구성 (위에서부터)

1. **상단 바** — 협회명, 메뉴(협회 소개·화보집·수업 안내·입문 가이드·수강 후기·자주 묻는 질문·오시는 길 — 1100px 이상에서 표시), 「수업 신청」 버튼
2. **히어로** — "파크골프, 처음이어도 쉽게 배워요", 수업 신청하기·📖 협회 화보집 보기(연두 강조)·카카오톡 문의 버튼, **화보집 표지 카드**(`./photobook/` 링크 — 공식 로고·PHOTOBOOK · 2026·구장 전경 `images/parkgolf-course.jpg`·"2026 협회 화보집 바로보기" 버튼), 핵심 정보 4개(요일·장소·대상·빈손 OK). PC(960px 이상)에서는 왼쪽 글 옆 오른쪽에, 모바일에서는 제목 아래 첫 화면 안에 카드가 먼저 보이고 버튼·핵심 정보가 이어집니다.
3. **협회 소개** — 공식 엠블럼(`images/logo.png`) + 쉬운 말로 하나씩 / 어르신·일반인 모두 / 1층 용품점과 함께 + **📖 협회 화보집 배너**(「📖 협회 화보집 보기」 → `./photobook/`, 「화보집 PDF 받기」 → `./photobook/한국파크골프교육협회_화보집.pdf`) + **파크골프장과 교육실 사진** 9장(전경 파노라마 1 + [현장 4 + 라운딩 가로 1 + 라운딩 2] 그리드 + 2층 협회 교육실 실내 강습 가로 1 — `./images/...` 상대 경로)
4. **수업 안내** — 정규 강습(매주 수·토 오전, 상황에 따라 변동 가능), 강습 장소, 1층 용품점 연계, 기관·복지관·단체 출강, **회비 3만 원**(협회 운영·필드 입장료·기타 경비 포함), **한국파크 회원 앱** 버튼(`app/?mode=member`)
5. **입문 가이드(책 코너)** — 채 잡는 법 / 공 치는 방법 / 기본 규칙 / 꼭 알아 둘 용어(티샷·홀인·파·버디), **교재 안내** 배너(표지 사진 `images/book-cover.jpg` + **파크골프 지도사 핵심가이드** · 지도사·심판 1·2급 자격과정 교재 · 기본 과정부터 지도자 과정까지 한 권으로 끝내기 · 교재 값 2만 원 — PC는 표지 왼쪽·모바일은 표지가 위에 오는 세로 배치)
6. **수강 후기** — 초보자·어르신 수강생 후기 3건
7. **자주 묻는 질문** — 아코디언 7개 (채가 없어도 되나요? / 언제 어디로 가나요? / 1층 용품점 이용 / 단체·기관 강습 / 수업 신청 방법 / 회비 / 교재)
8. **신청·문의** — 전화 `061-371-0440`, 카카오톡 1:1 오픈채팅(`https://open.kakao.com/o/pwtRZKYi`) 바로 연결, 수업 신청 카드 + 신청 시 알려 주실 내용
9. **오시는 길** — 전남광주통합특별시 화순군 화순읍 중앙로 63 (1층 한국파크골프용품점 · 2층 한국파크골프교육협회), 대표(한국파크골프교육협회 윤학근 · 1층 한국파크골프용품점 윤동근), 전화 `061-371-0440`, 팩스 `061-371-0441`, OpenStreetMap 지도, 카카오맵 보기·길찾기·네이버 지도 버튼
10. **푸터** — 대표 윤학근, 주소·전화·팩스, 1층 한국파크골프용품점(대표 윤동근)
11. **모바일 하단 고정 바** (720px 이하) — 「전화 상담」(`tel:061-371-0440`), 「수업 신청」 버튼

## 버튼·팝업 동작

- **수업 신청하기** — 팝업에서 성함·연락처(선택: 오실 날, 처음이신지)를 입력하면
  - 「문자로 신청하기」 → 휴대폰 문자 앱에 `sms:061-371-0440?body=…` 내용이 미리 채워져 열립니다.
  - 「전화로 신청하기」 → `tel:061-371-0440`으로 바로 전화 연결.
  - 이 화면에서 자동으로 전송·저장되는 것은 없습니다(서버 없음).
- **카카오톡 문의** — 히어로의 「카카오톡 문의」 버튼과 신청·문의 섹션의 「카카오톡 문의하기」 버튼 모두 협회 1:1 오픈채팅(`https://open.kakao.com/o/pwtRZKYi`)으로 새 창(`target="_blank" rel="noopener"`)에서 바로 열립니다. (준비 중 안내 팝업은 없앴습니다.)
- **회원 앱 열기** — 같은 사이트의 `app/?mode=member`로 이동합니다. (배포 주소 기준 `https://cleaner-hk-maker.github.io/hanguk-parkgolf/app/?mode=member`)

## 협회 화보집 (`photobook/`)

- **웹 화보** `photobook/index.html` — 홈페이지와 같은 흰 배경 + 보라(`#6D28D9`) + 연두(`#84CC16`) 디자인. 한 화면에 사진 한 장씩 크게 보여 주고, 아래 「◀ 이전 / 다음 ▶」 큰 버튼, 손가락 스와이프, 마우스 휠, 키보드 ←/→, 상단 「목차」로 14쪽을 넘겨 봅니다. 주소 뒤에 `#p3`처럼 붙이면 그 쪽으로 바로 열립니다.
- **PDF 화보집** `photobook/한국파크골프교육협회_화보집.pdf` — A4 가로 14쪽. 인쇄하거나 카카오톡으로 보낼 때용. 인쇄용 원본은 `photobook/print.html`입니다.
- **쪽 구성(14쪽, 사진 13장 + 로고)**: ① 표지(로고·구장 전경·협회명·대표) ② 여는 글 ③ 1장 2층 교육실(`parkgolf-classroom.jpg`) ④ 1장 교육실 풍경(`parkgolf-classroom-2.jpg`) ⑤ 2장 푸른 잔디와 가을 단풍 속으로(`parkgolf-mountain.jpg`) ⑥ 가을 단풍 구장(`parkgolf-autumn.jpg`) ⑦ 단풍길 산책(`parkgolf-autumn-walk.jpg`) ⑧ 7번 홀 티샷(`parkgolf-tee-7.jpg`) ⑨ 어드레스 자세(`parkgolf-swing.jpg`) ⑩ 함께하는 라운딩(`parkgolf-round-1.jpg`) ⑪ 한 홀 한 홀(`parkgolf-round-2.jpg`·`round-3.jpg`) ⑫ 함께 웃는 회원들(`parkgolf-group.jpg`) ⑬ 다 같이 파이팅(`parkgolf-fighting.jpg`) ⑭ 끝장 — 강습 일시·장소·회비 3만 원·교재 2만 원·전화/팩스/카카오톡·홈페이지
- **PDF 다시 만들기**: `photobook/print.html`을 Chromium headless로 `page.pdf({width:'297mm', height:'210mm', print_background:true, prefer_css_page_size:true})` 하면 됩니다.
- 사진이나 문구를 고칠 때는 `photobook/index.html`과 `photobook/print.html` 두 파일을 함께 고치고 PDF를 다시 만드세요.

## 자주 바꾸는 내용

`index.html` 안에서 찾아 바꾸면 됩니다.

- 전화번호: `0613710440` (tel 링크) / `061-371-0440` (표시), 7곳 정도
- 팩스: `061-371-0441`
- 주소: `전남광주통합특별시 화순군 화순읍 중앙로 63`
- 강습 시간: `매주 수요일 · 토요일 오전` (시간은 상황에 따라 바뀔 수 있음 — `index.html`에서 `오전`으로 검색)
- 회비: `3만 원` (협회 운영·필드 입장료·기타 경비 포함 — `index.html`에서 `3만 원`으로 검색)
- 교재: `기본 과정부터 지도자 과정까지 한 권으로 끝내기`, 교재 값 `2만 원` (입문 가이드 교재 안내 배너·FAQ — `index.html`에서 `한 권으로 끝내기`·`2만 원`으로 검색)
- 카카오톡 1:1 오픈채팅 링크: `https://open.kakao.com/o/pwtRZKYi` (`index.html`에서 `open.kakao.com`으로 검색 — 히어로 버튼·신청·문의 카드 2곳, README 주석 포함)
- 대표: 협회 대표 `윤학근`, 1층 용품점 대표 `윤동근` (오시는 길 카드 `대표` 행과 푸터에 있음 — `index.html`에서 `윤학근`·`윤동근`으로 검색)
- 후기 문구: `<!-- 후기 문구: … -->` 주석 아래 `review-card` 3개 (실제 수강생 후기로 교체)
- FAQ: `<details class="faq-item">` 항목
- 색: `<style>` 맨 위 `:root`의 `--purple-*`, `--lime-*` 값

## 배포

`deploy/hanguk-parkgolf/` 저장소에서 `index.html`을 동기화한 뒤 `main`과 `gh-pages` 두 브랜치에 함께 커밋·푸시해야 라이브에 반영됩니다. (GitHub Pages 소스: `gh-pages` 브랜치 `/`)

```bash
cp -r 한국파크골프교육협회/index.html 한국파크골프교육협회/README.md 한국파크골프교육협회/images deploy/hanguk-parkgolf/
cp -r 한국파크골프교육협회/photobook deploy/hanguk-parkgolf/
rm -f deploy/hanguk-parkgolf/photobook/preview*.png
deploy/hanguk-parkgolf/  # 로컬 확인 후
cd deploy/hanguk-parkgolf
git add -A && git commit -m "…"
git push origin main
git checkout gh-pages && git checkout main -- . && git commit -am "…" && git push origin gh-pages
git checkout main
```
