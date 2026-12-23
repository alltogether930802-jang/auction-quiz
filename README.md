# 동행경매스터디 · 오늘의 경매 퀴즈

경매스터디 회원용 3지선다 퀴즈 페이지 (GitHub Pages).
주소: https://alltogether930802-jang.github.io/auction-quiz/

## 새 문제로 바꾸는 방법
`index.html` 안의 **`const QUIZ_DATA = { ... };`** 블록만 통째로 교체하면 됩니다.
- `title` / `subtitle` : 화면 제목과 부제
- `questions[]` : `no`, `level`, `question`, `choices`(3개), `answer`(①=1, ②=2, ③=3), `explanation`
- `summary[]` : 결과 화면 아래 "오늘의 핵심 요약" (`num` / `sub` / `one`)

## 응답 수집(구글 시트) 연결
`const SCRIPT_URL = "";` 에 Apps Script 웹앱 URL을 넣으면 제출 시 자동 전송됩니다.
비워 두면 전송 없이 채점·해설만 표시됩니다.

## 날짜별 주소 규칙 (중요)
- 퀴즈는 날짜별 주소로 나눕니다. 예: `2026-12-22/index.html`, `2026-12-23/index.html`
- 카톡방 공유는 반드시 그 날짜 주소로 합니다. 예: https://alltogether930802-jang.github.io/auction-quiz/2026-12-23/
- 새 퀴즈가 나오면 새 날짜 폴더를 새로 만들고, 이전 날짜 폴더는 건드리지 않습니다. 그래야 어제 공유한 링크가 오늘 문제로 바뀌지 않습니다.
- 메인 주소 `/`(`index.html`)는 최신 날짜 폴더로 이동시키는 용도입니다. 새 퀴즈를 올릴 때 메인 이동 대상만 새 날짜로 바꿉니다.
- 각 날짜 페이지의 canonical/og:url과 공유 버튼은 자기 날짜 주소를 가리켜야 합니다.
