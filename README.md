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
