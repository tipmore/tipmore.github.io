# 국내 여행 숙소·놀거리 모음 (통합 프로필 링크 페이지)

`@life.stylegoup` · `@tamtamview` · `@new.spics` 세 스레드 계정에서 발행한 국내 여행 숙소·놀거리 링크를 **번호로 바로 찾는** 정적 페이지입니다.
광고·트래킹 스크립트 0개, 외부 폰트·이미지 요청 0개로 동작합니다. (GitHub Pages: `https://tipmore.github.io/`)

## 파일 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 페이지 본체 (HTML + CSS + JS 한 파일). 상단 고정 공정문구 배너, 검색창, 필터 칩, 카드 목록. 스크립트 안 `links-data`에 최신 데이터 스냅샷이 내장되어 있어 파일만 열어도 목록이 보입니다. |
| `links.json` | 링크 데이터 원본. 사이트로 열면 `index.html`이 이 파일을 읽어 최신 내용으로 자동 반영합니다. |
| `README.md` | 이 문서. |

## 표시 규칙

- **상단 고정 배너 문구**: `[광고] 쿠팡 파트너스 활동으로 수수료를 받습니다.` (`links.json`의 `disclosure` 값과 같습니다.)
- **번호**: 오래된 발행일 순으로 `#1`부터 차례대로 부여합니다. 화면은 번호가 높은(최신) 항목이 맨 위이며, 정렬 버튼으로 오래된순으로 바꿀 수 있습니다.
- **중복 링크**: 같은 쿠팡 단축링크를 두 계정이 올린 경우 한 항목으로 합치고 `threads`에 두 스레드 링크를 모두 넣습니다. (예: `#3` 공주 초이 한옥호텔)
- **검색**: 번호(`35`, `#35`)는 정확히 그 번호만, 지역(`속초`)·숙소명(`아쿠아리움`)·유형(`온천`)·계정·키워드는 즉시 필터링됩니다. 여러 단어를 띄어 쓰면 모두 포함한 항목만 남습니다.
- **필터 칩**: `전체` · `숙소` · `온천·스파` · `실내·티켓` · `강원` · `제주` · `경상·전라` · `수도권·충청`
- **링크 속성**: 쿠팡 링크는 모두 `target="_blank" rel="noopener noreferrer nofollow sponsored"`.

## 새 스레드 발행 후 항목 추가 방법

1. `links.json`의 `items` 배열 끝에 새 항목을 추가하고 `no`를 마지막 번호의 다음 번호로 적습니다.
   ```json
   {
     "no": 40,
     "title": "숙소·상품 이름",
     "region": "강원",
     "types": ["숙소"],
     "date": "2026-12-24",
     "accounts": ["@life.stylegoup"],
     "url": "https://link.coupang.com/a/...",
     "threads": ["https://www.threads.com/@life.stylegoup/post/..."],
     "keywords": ["속초", "검색어"]
   }
   ```
   - `region`: `강원` / `제주` / `경상·전라` / `수도권·충청` 중 하나
   - `types`: `숙소` / `온천·스파` / `실내·티켓` (여러 개 가능)
   - `url`: **스레드 3번 답글에 단 쿠팡 파트너스 링크를 글자 그대로** 복사해 넣습니다. (수정 금지)
2. `index.html` 내장 데이터도 같이 갱신해야 로컬 미리보기·첫 화면 표시가 최신이 됩니다. (방법: Pickle에게 "링크 페이지에 N번 추가해줘"라고 요청하거나, `<script id="links-data">` 안의 JSON을 `links.json` 내용으로 바꿔 주세요.)
3. 사이트(GitHub Pages)에 배포: 저장소 `tipmore/tipmore.github.io`의 `main` 브랜치에 `index.html`·`links.json`·`README.md`를 올리면 1~2분 뒤 `https://tipmore.github.io/`에 반영됩니다.

## 제작 기록

- 2026-12-24 기준 정리: 2026-12-20 ~ 2026-12-24 발행분 중 링크 없는 예열글 제외, 같은 링크 중복 1건 합침 → **총 39건 (`#1` ~ `#39`)**
  (강원 15 · 경상·전라 13 · 수도권·충청 6 · 제주 5 / 숙소 36 · 온천·스파 10 · 실내·티켓 2 — 복수 유형 포함)
- 데이터 출처: `memory/topics/korean-travel-threads/docs/published.md`, `downloads/morning-3accounts-2026-12-24/publish-record.md`, `downloads/afternoon-3accounts-2026-12-24/publish-record.md`, `downloads/evening-3accounts-2026-12-23/publish-record.md`
