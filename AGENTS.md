# Hidden Matgo (히든 맞고) 작업 메모

- 진입점: `index.html` 단일 파일(HTML/CSS/JS 내장), 자산은 `assets/`.
- v0.3.7(항목21): 히든 흔들기(비밀 흔들기) 상태는 `game.hiddenShake[owner]`, 원천 상태는 `game.shaken`, `game.cpuShaken`, `game.fourCombo`, `game.shakeOffered`에 있다.
  - 표시/공개 여부는 `isShakeVisibleTo(owner, viewer, revealed)`로만 판정한다(owner===0 하드코딩 금지).
  - **온라인 1:1 PvP 서버 동기화 시**: 흔들기 원천 필드(`hiddenShake`, `shaken`, `cpuShaken`, `fourCombo`, `shakeOffered`)와 비밀 흔들기 여부는 상대 클라이언트로 직렬화/브로드캐스트하지 말 것. `pending.hiddenShake` 공개는 `reveal()` 시점의 공개 이벤트(또는 판 종료 정산)에서만 전송하고, 그 전까지 상대 화면에는 배너·반응 멘트·음성·상태 표시를 보내지 않는다.
- 모든 대국 중 선택(바닥 같은 달 2장 선택, 9월 열끗/쌍피, 흔들기, 고/스톱, 총통 고/스톱, 쓰리뻑, 스페셜 히든패 선택)에는 7초 카운트다운과 0초 자동 선택이 적용된다(`chooseTimed`, `choiceCountdown`, `selectCapture`, `chooseSpecialCapture`).
