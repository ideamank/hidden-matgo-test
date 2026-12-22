# Hidden Matgo (히든 맞고) 작업 메모

- 진입점: `index.html` 단일 파일(HTML/CSS/JS 내장), 자산은 `assets/`.
- v0.3.7(항목21): 히든 흔들기(비밀 흔들기) 상태는 `game.hiddenShake[owner]`, 원천 상태는 `game.shaken`, `game.cpuShaken`, `game.fourCombo`, `game.shakeOffered`에 있다.
  - 표시/공개 여부는 `isShakeVisibleTo(owner, viewer, revealed)`로만 판정한다(owner===0 하드코딩 금지).
  - **온라인 1:1 PvP 서버 동기화 시**: 흔들기 원천 필드(`hiddenShake`, `shaken`, `cpuShaken`, `fourCombo`, `shakeOffered`)와 비밀 흔들기 여부는 상대 클라이언트로 직렬화/브로드캐스트하지 말 것. `pending.hiddenShake` 공개는 `reveal()` 시점의 공개 이벤트(또는 판 종료 정산)에서만 전송하고, 그 전까지 상대 화면에는 배너·반응 멘트·음성·상태 표시를 보내지 않는다.
- 모든 대국 중 선택(바닥 같은 달 2장 선택, 9월 열끗/쌍피, 흔들기, 고/스톱, 총통 고/스톱, 쓰리뻑, 스페셜 히든패 선택)에는 7초 카운트다운과 0초 자동 선택이 적용된다(`chooseTimed`, `choiceCountdown`, `selectCapture`, `chooseSpecialCapture`).

- v0.3.8(세로형 전용 작업, 가로형 CSS 불변):
  - 항목1 9월 열끗↔쌍피 중복 팝업: `game.cupAutoOfferedTurn`(턴 키 `cupTurnKey()`: turns[0]+':'+turns[1], pending 있으면 owner 차례 반영)로 같은 턴 자동 팝업(`offerCupSwitch`) 1회만. `chooseSeptember(0)`·`editCup`·`offerCupSwitch` 오픈 시 턴 키 마크, 가드로 막히면 `game.cupOfferKey`만 갱신(다음 턴·점수 상태 변경 시 재제공). 수동 전환(9월 패 탭 `editCup`, 고/스톱 창 전환 버튼)은 무제한 유지.
  - 항목2 카운트다운 음성: `countdownVoice` 상태 + `startCountdownVoice()/stopCountdownVoice()/countdownVoiceTick(session,remaining)` — `choiceCountdown(secondsEl,deadline,session)`에서 매 초 한국어 TTS("7"…"1", muted 존중). `chooseTimed`·`selectCapture`·`chooseSpecialCapture`에 세션 연결, 수동 선택/닫힘 시 즉시 `stopCountdownVoice()`. 0초 타임아웃은 `randomTimedChoice(dialog,fallback)`(보이는 `button[value]` 중 `cup` 토글 제외 무작위), `selectCapture`는 `matches` 중 무작위. `stopVoices()`는 카운트다운 발성이 끊기면 `countdownVoice.second=null`로 다음 틱 재발성.
  - 항목3 히든/스캔 음성: `announceHiddenUse()`는 `pickKoVoice()`+`fallbackOnStall:true`(TTS onstart watchdog 800ms 후 hidden.mp3 폴백), 히든 버튼 클릭에서 `unlock()`. 스캔 결과는 `playEffect`에서 [녹음 큐 scan-ok/scan-no.mp3] → `queueScanResultIntro(scanner,hit)`의 `SCAN_RESULT_VOICE_POOLS`('0-hit'/'0-miss'/'1-hit'/'1-miss' 전용 풀) → `charEffectReaction` 캐릭터 TTS 순. `charSay`는 `canSpeech()`이면 ko 음성 객체가 없어도 lang='ko-KR' TTS 시도. `scanCard`의 win-pi/lose-pi는 non-urgent.
  - 항목4 Non-blocking: `waitPresentation(ms)`/`pausePresentation(ms)`+`presentationSkipBurst`, `dismissTransientPopups()`, `skipPresentation()`, `resetPresentationSkip()`. 화면 `pointerdown`/Enter(열린 dialog 내부 제외) 시 진행 중 음성·일회성 팝업(overlay·hiddenResults·fxPop 등) 정리 후 연출 대기 즉시 해제. 사용자 시작 액션(`play`·`scan`·`useCupControl`·`useHandBonus`·hide 버튼·`begin`)에서 버스트 리셋, 흐름 종료 시(`play`/`scanCard`/`useCupControl`/`begin`)에도 리셋.
  - 항목5 점수 박스 동일화: 세로형 @media 끝 CSS에서 `#cpuEat>#cpuScoreBadge`/`#youEat>#youScoreBadge`(+ `:has(.go-count-badge/.ppeok-count:not([hidden]))` 변형) 공통 고정 규칙으로 양쪽 모두 padding 2px 5px·gap 3px·span clamp(10.5px,2.75cqw,12px)·b clamp(13.5px,3.75cqw,16.5px) 강제(실측 차 0px).
  - 항목6 코인 연출: `animateCoinsTransfer` 재작성 — `popover="manual"` top-layer 레이어(z-index 9999), 38~50px 골드 스택(₩ 디스크·하이라이트·그림자), 좌표·호 궤적 화면 안 클램프, 1240~1310ms(+스택별 90ms 지연), `playCoinJingle`(Web Audio, 15 clinks, muted 존중). `coinTransferEl`은 `'mission'`(MISSION 박스) 지원. 호출: `coinCardReward`(돼지·황금), `resolvePpeok`, `checkMissions`(coin 보상, 'mission'→계정), `finish`(승리 정산, 패자→승자, dialog.showModal 뒤).
  - 항목7 스캔 결과 팝업: `showScanResult` 빈자리 안내를 제목 줄로 합침, 세로형 CSS에서 `#hiddenResults` grid 행 auto·overflow visible·패널 하단 패딩 7px·한 장짜리 패널 카드 clamp(30px,min(12cqw,4.6cqh),46px)(`:only-child`만). 팝업 존 최소 높이(110)는 그대로 유지.
  - 항목8·9 어필 멘트: `EXTRA_LINES_8`(10인 캐릭터 hidden·reveal·scanOk·scanMiss·scanCaught 각 3줄) + `V038_APPEAL`(cup/special/hiddenBonus/hiddenShake/hiddenJjok/hiddenTtadak/hiddenSweep) + `AWARD_PHRASES['히든 쪽/따닥/판쓸']` 신설·'히든 자뻑/히든 뻑 회수' 보강. 비밀 흔들기 어필은 owner===0 메시지에만.

- v0.3.9(코인 10억 통일):
  - 초기 보유 코인/자동 충전 금액 상수 `startingCoins=1_000_000_000`(플레이어), `cpuStartingCoins=1_000_000_000`(컴퓨터) — 양쪽 모두 10억.
  - 로드 시 마이그레이션 `profile.startingCoinsV39`: 기존 저장 잔액이 10억 미만이면 각각 10억으로 충전, 10억 이상 보유 유저 잔액은 그대로 보존(깎지 않음). `startingCoinsV84` 블록 다음에 실행.
  - `autoRechargeBroke(stake=series?.stake??1000)`: 잔액이 `Math.max(1, roomMinimum[stake])` 미만(0 이하 포함, 현재 방 입장/베팅 불가 수준)이면 `startingCoins`/`cpuStartingCoins`(10억)로 자동 충전하고 충전된 owner 배열(0=나,1=컴퓨터)을 반환. 충전 시 `saveProfile()`+`wallet()` 즉시 호출.
  - 호출 지점: 로드 직후, `startMatchAfterChar`(방 선택 전, stake 1000 기준), `begin()`(다음 판 진입 시 series.stake 기준), `coinCardReward()`(황금패·돼지패 정산 후), `resolvePpeok()`(뻑 보상 정산 후), `finish()`(정산·연승 보너스 반영 후). `saveProfile()`은 이제 CPU 잔액을 조용히 채우지 않고 비정상(NaN/Infinity) 값만 보정하므로 자동 충전은 항상 `autoRechargeBroke`를 거친다.
  - 안내/로그: 상태줄 `message()`와 코인 이동 라벨에 `… 자동 충전 +1,000,000,000 코인 (10억)` 문구(`rechargeNoticeText(owners)`) 추가. 대국 중 충전은 `game.autoRecharges`에 기록해 `finish()`의 코인 정산 로그(`coinLines`)에 `내/컴퓨터 자동 충전 | +1,000,000,000 코인 (10억)` 행으로 표시하고, 플레이어 측 대국 중 충전액은 `기타 대국 보상` 계산에서 차감한다. 정산 후 충전도 같은 행으로 표시.
  - `<title>`·헤더 버전·CHARACTER SELECT 문구 `v0.3.9`로 갱신. UI/레이아웃/가로형 CSS 변경 없음.
