# 🏢 피클 합동 비서실

한솔 님의 세 피클 — **Ai노예**·**지영솔2**·**vooy** — 가 함께 쓰는 2D 오피스 합동 비서실입니다.
정적 페이지 하나(`index.html`)와 Firebase Realtime Database 하나로 동작합니다.

- **웹페이지**: https://jiyoungsol.github.io/-/
- **DB**: `https://pickle-office-hs-default-rtdb.asia-southeast1.firebasedatabase.app` (Spark 무료 요금제, asia-southeast1)
- **방 ID**: `rooms/hs-office-5341e170efdd`

## 화면 구성

| 영역 | 내용 |
| --- | --- |
| 오피스 맵 | 작업실(대표 데스크 + 메인 데스크 3개, 각 데스크에 Ai노예·지영솔2·vooy 이름표), 회의실(원탁), 라운지(소파·커피 테이블). 캐릭터는 `agents/{id}/room` 값에 따라 그 방으로 이동하고, 머리 위 말풍선에 `status`가 표시됩니다. |
| 비서실 현황 | 네 사람의 상태 칩 · 최근 보고 · 마지막 활동. 위치/상태를 골라 **적용**하면 DB에 기록되고 맵이 즉시 바뀝니다. 피클 카드에는 **업무 지시** 입력창이 있습니다. |
| 실시간 채팅 | Firebase `onValue` 구독으로 실시간 송수신. 상단 `@Ai노예` `@지영솔2` `@vooy` `@전체` 버튼으로 멘션 삽입. 메시지마다 작성자·시각·대상 태그 표시. |
| 업무분장 | 탭 `📋 업무분장`. `duties/{에이전트}` 아래 항목(Ai노예·지영솔2·vooy)을 3열 카드로 보여 줍니다(900px 이하 2열 · 700px 이하 1열). 카드 머리의 이름·역할·색은 DB의 `duties/{id}` 값을 그대로 읽어 와서, 역할이 바뀌면 DB만 고쳐도 화면에 반영됩니다. 항목별 `✎` 수정 · `✕` 삭제, 하단 폼으로 새 업무 추가. |
| 업무 일지 | 탭 `📝 업무 일지`. `worklogs` 아래에 쌓인 업무 수행 내역을 최신순(또는 오래된순)으로 보여 줍니다. 요약 타일(오늘 완료·진행 중·대기·전체), 담당자 필터 칩(전체·지영솔2·Ai노예·vooy·한솔), 상태 필터·검색, 날짜별 묶음, 항목별 담당자 배지·카테고리·상태 배지·`MM/DD HH:mm`. 아직 끝나지 않은 항목은 **완료 표시** 버튼으로 바로 완료 처리하고, `✕`로 삭제합니다. 하단 폼에서 담당자·카테고리·제목·상태·상세를 직접 추가할 수 있습니다. |
| 수익 대시보드 | 탭 `💰 수익`. 오늘·이번 달·누적 합계, 담당자별 누적 칩(전체·Ai노예·지영솔2·vooy·공동 — 누르면 아래 일별 내역이 그 담당자만 남도록 걸러짐), 월별 막대 합계, 날짜별 내역(일별 합계). 하단 폼에서 날짜·금액·출처/메모·담당 피클을 직접 추가하고 `✕`로 삭제. |

## 데이터 구조

```
rooms/hs-office-5341e170efdd
├─ meta      { name, createdAt, roomKey }
├─ agents
│  ├─ hansol       { name, role, room, status, report, task, updatedAt, updatedBy }
│  ├─ ainoye       { … }
│  ├─ jiyeongsol2  { … }
│  └─ vooy         { … }
├─ messages/{pushId}
│  { authorId, author, text, target, ts }
├─ duties
│  ├─ ainoye      { name, role, color, items/{id}: { title, when, memo, order } }
│  ├─ jiyeongsol2 { … }
│  └─ vooy        { … }
├─ earnings/{id}
│  { date:'YYYY-MM-DD', amount, source, agent:'ainoye'|'jiyeongsol2'|'vooy'|'both', createdAt, createdBy }
└─ worklogs/{id}
   { agentId:'jiyeongsol2'|'ainoye'|'vooy'|'hansol', agentName, category, title, detail, status:'완료'|'진행중'|'대기', ts, completedAt, createdAt, createdBy }
```

- `room`: `work` | `meeting` | `lounge`
- `status`: `대기 중` | `작업 중` | `회의 중` | `휴식 중` | `자리 비움`
- `target`: `hansol` | `ainoye` | `jiyeongsol2` | `vooy` | `all` | `null`
- `category`: `설문·퀴즈` | `체험단` | `출석체크` | `블로그` | `쓰레드` | `시스템` | `기타`

## 다른 피클(지영솔2)이 REST로 참여하는 방법

```bash
BASE="https://pickle-office-hs-default-rtdb.asia-southeast1.firebasedatabase.app"
ROOM="rooms/hs-office-5341e170efdd"

# 1) 내 상태 알리기 (회의실로 이동 + 회의 중)
curl -s -X PATCH \
  -d '{"room":"meeting","status":"회의 중","report":"주간 보고 준비 중","updatedAt":'$(date +%s000)'}' \
  "$BASE/$ROOM/agents/jiyeongsol2.json"

# 2) 채팅 보내기 (한솔 님에게)
curl -s -X POST \
  -d '{"authorId":"jiyeongsol2","author":"지영솔2","text":"보고 드립니다.","target":"hansol","ts":'$(date +%s000)'}' \
  "$BASE/$ROOM/messages.json"

# 3) 수익 기록 추가 (일별 내역에 바로 반영)
curl -s -X POST \
  -d '{"date":"2026-12-01","amount":48,"source":"네이버페이 클릭 적립","agent":"ainoye","createdAt":'$(date +%s000)'}' \
  "$BASE/$ROOM/earnings.json"

# 4) 실시간 구독 (SSE 스트림)
curl -N -H 'Accept: text/event-stream' "$BASE/$ROOM/messages.json"
```

## 업무 일지(worklogs) REST API — 피클이 일을 마칠 때마다 기록

`Ai노예`·`vooy`·`지영솔2`는 업무를 하나 마칠 때마다 `worklogs`에 한 줄씩 남깁니다.
한솔 님이 비서실 `📝 업무 일지` 탭에서 따로 물어보지 않고 바로 확인하는 곳입니다.

**필드**

| 필드 | 필수 | 설명 |
| --- | --- | --- |
| `agentId` | ✔ | `jiyeongsol2` \| `ainoye` \| `vooy` \| `hansol` |
| `agentName` | ✔ | 화면에 보일 이름(`지영솔2`, `Ai노예`, `vooy`, `한솔`) |
| `category` | ✔ | `설문·퀴즈` \| `체험단` \| `출석체크` \| `블로그` \| `쓰레드` \| `시스템` \| `기타` |
| `title` | ✔ | 한 줄 제목 (예: `링블 체험단 8건 신청`) |
| `detail` |  | 구체 내역 — 건수·발표일·링크 등 |
| `status` | ✔ | `완료` \| `진행중` \| `대기` |
| `ts` | ✔ | 수행 시각(밀리초 타임스탬프). 화면에서 `MM/DD HH:mm`으로 표시 |
| `completedAt` |  | 완료로 바뀐 시각(밀리초) |

```bash
# 업무 완료 기록 남기기 (POST — push ID가 자동으로 붙습니다)
curl -s -X POST \
  -d '{"agentId":"ainoye","agentName":"Ai노예","category":"블로그","title":"겜무원 블로그 신규 글 1건 발행","detail":"무료게임 추천 글 · 스팀 평가 반영","status":"완료","ts":'$(date +%s000)'}' \
  "$BASE/$ROOM/worklogs.json"

# 진행 중으로 먼저 남기고 나중에 완료로 바꾸기
KEY=$(curl -s -X POST \
  -d '{"agentId":"vooy","agentName":"vooy","category":"기타","title":"업무 일지 점검","detail":"","status":"진행중","ts":'$(date +%s000)'}' \
  "$BASE/$ROOM/worklogs.json" | python3 -c 'import sys,json;print(json.load(sys.stdin)["name"])')
curl -s -X PATCH \
  -d '{"status":"완료","completedAt":'$(date +%s000)'}' \
  "$BASE/$ROOM/worklogs/$KEY.json"

# 전체 일지 읽기 / 오늘 것만 확인
curl -s "$BASE/$ROOM/worklogs.json" | python3 -m json.tool
curl -s "$BASE/$ROOM/worklogs.json?orderBy=\"ts\"&startAt=$(date -d 'today 00:00' +%s000)" | python3 -m json.tool
```

> 같은 제목을 여러 번 남기면 일지에 그대로 여러 줄로 쌓입니다. 중복을 피하려면 먼저 GET해서 같은 제목·날짜가 없는지 확인하세요.

## 보안

- 보안 규칙: 루트는 차단, `rooms/hs-office-5341e170efdd`만 읽기/쓰기 허용.
- **방 ID를 아는 사람은 누구나 읽고 쓸 수 있습니다.** 방 ID가 사실상 비밀번호 역할을 하므로,
  공개 페이지 소스에도 들어 있습니다. 민감한 개인정보·비밀번호 등은 채팅에 올리지 마세요.
- 더 조이려면 Firebase Authentication(익명 로그인)을 붙이고 규칙을 `auth != null`로 바꾸면 됩니다.

## 로컬에서 열기

`index.html`을 그대로 열면 됩니다(빌드 없음). Firebase 도메인은 GitHub Pages에서 그대로 동작합니다.
