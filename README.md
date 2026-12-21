# Open-WebUI

Open WebUI 에 올려 쓰는 Function 코드 보관소 — 와 그것을 **air-gap 에서 올리고 업그레이드하는 패키지**(`deploy/`).

| 디렉터리 | 무엇 |
|---|---|
| `functions/` | PAIS Multi-Agent Pipe (아래) |
| `static/custom.css` | 159 화면 손질(아래) |
| `scripts/update_function.py` | 파이프를 API 로 Open WebUI 에 밀어 넣기 |
| `deploy/` | **0.14.3(차트 19.3.0) — 0.10.2 에서 올리는 절차·반입 패키지와 빌트인 계정 새 설치(E절)** — `deploy/README.md` 부터. 인터넷 PC 의 `bundle/make_bundle.sh`, bastion 의 `bastion/01~06` |
| `tests/` | 파이프·values 합치기 단위 시험 (`python3 -m unittest discover -s tests`) |

## functions/pais_multi_agent_pipe.py

PAIS(VMware Private AI Services) 의 Agent 들을 Open WebUI 모델로 노출하는 Pipe.
Authentik OAuth2 password grant 로 토큰을 받거나, PAIS 3.0 built-in 환경에서는 PAIS API 토큰을 그대로 쓴다(`AUTH_MODE`).

### 적용

1. Open WebUI 관리자 → Functions → PAIS Multi Agent Pipe → 코드를 이 파일로 바꾸고 저장.
   또는 API 로: `OPENWEBUI_URL=https://<open webui> OPENWEBUI_KEY=<관리자 API 키> python3 scripts/update_function.py --insecure`
   (현재 함수의 이름·meta 는 두고 `content` 만 이 파일로 바꾼다).
2. **Valves 에서 `Oidc Client Id` 와 `Oidc Password` 를 넣는다.** 이 저장소는 공개라 두 값을 코드에 두지 않는다.
   코드를 바꿔 저장하면 Valves 가 빈 기본값으로 돌아갈 수 있다(2026-10-22, Valve 를 더한 판에서 실제로 비워짐 →
   `invalid_client`). **코드를 바꾼 뒤에는 항상 Valves 의 Client Id·Password 를 다시 확인한다.**

### PAIS 3.0 built-in 인증 — API 토큰 모드 (2026-12-21, v0.2.0)

PAIS 3.0 을 OIDC 없이 built-in(staticCredentials) 계정으로 세운 환경에는 Authentik 이 없다. 그때는 PAIS 에
로컬 계정으로 로그인해 API 토큰을 발급받고, 파이프가 그 토큰을 그대로 `Authorization: Bearer` 로 보낸다.

| Valve | 기본 | 뜻 |
|---|---|---|
| `AUTH_MODE` | `authentik` | `authentik` = 지금까지처럼 Authentik password grant / `api_token` = 아래 토큰을 그대로 사용 (`token`·`api_key` 도 같은 뜻, 대소문자·앞뒤 공백 무시) |
| `PAIS_API_TOKEN` | (빈 값) | `api_token` 모드의 PAIS API 토큰. 저장소에 두지 않고 Valves 에만 넣는다 |

- 기본값이 `authentik` 이라 기존 설치는 코드를 바꿔도 동작이 같다.
- `api_token` 모드에서는 `AUTHENTIK_TOKEN_URL`·`OIDC_*` 를 읽지 않는다(비워 둔다).
- 토큰 모드에서 PAIS 가 401 을 주면 재발급을 시도하지 않고 바로 오류를 보인다 — 정적 토큰이 회수·만료된 것이므로 PAIS 에서 새로 발급해 Valves 에 넣는다.
- 토큰이 비어 있으면 모델 목록에 `PAIS API 토큰 실패: AUTH_MODE=api_token 인데 PAIS_API_TOKEN 이 비어 있습니다.` 가 뜬다.

새 Open WebUI 에 API 로 한 번에 올리는 예(관리자 로그인 세션으로 호출 — Open WebUI 의 API Keys 설정을 켜지 않아도 된다,
비밀번호·토큰은 `read -rs` 로 받는다): `/api/v1/auths/signin` → `/api/v1/functions/create`(있으면 `/id/<id>/update`)
→ `/api/v1/functions/id/<id>/valves/update`(`AUTH_MODE=api_token`, `PAIS_API_TOKEN`, `PAIS_API_BASE_URL`, `VERIFY_SSL`)
→ 꺼져 있으면 `/api/v1/functions/id/<id>/toggle`. Valves 저장은 전체를 덮으므로 바꿔 쓰던 다른 Valve 가 있으면 같이 넣는다.
2026-12-21 rangers.lab 의 Open WebUI 0.14.3(차트 19.3.0, 빌트인 계정 전용, `chat.rangers.lab`)에 이 방법으로 올려 PAIS 에이전트 5개 목록·응답을 확인했다.

### 대화 이력 다듬기 (2026-10-22 추가)

에이전트가 앞 답의 KB 글을 베껴 도구 없이 답하던 문제(BRCM-MCP 쇼케이스 리허설)를 막는다.

| Valve | 기본 | 뜻 |
|---|---|---|
| `HISTORY_MODE` | `strip_kb` | `full` 이력 그대로 / `strip_kb` KB 가 든 이전 답은 짧은 표시로 / `user_only` 이전 답 모두 짧은 표시로 / `last_only` 마지막 질문만 |
| `MAX_HISTORY_TURNS` | 6 | 마지막 질문 앞에 남길 이전 대화 쌍 수 |
| `KEEP_ANSWER_CHARS` | 600 | KB 가 아닌 이전 답을 남길 글자 수 |
| `STRIP_TABLES` | 켬 | (10-22 추가) `strip_kb` 에서 이전 답의 마크다운 표를 "(표 N행 생략 — 첫 열: a, b, c …; 지금 값은 도구로 다시 조회)" 한 줄로(첫 열 값 최대 8개). 표 밖 문장은 남는다. (11-10) 머리 줄도 남기지 않고, ```mermaid 차트 블록은 "(차트 생략 — 지금 값은 도구로 다시 조회)" 로 바꾼다 |
| `KEEP_TABLE_HEADER` | 끔 | (11-10 추가) 켜면 표의 머리 줄을 남긴다(11-10 이전 동작). 머리 줄이 남아 있던 두 답에서 모델이 같은 머리 줄로 없는 행을 지어 냈다 |
| `SAME_QUESTION_HINT` | 켬 | (10-22 추가) 같은 채팅에서 이전과 같은 질문이면 "(같은 질문: 값이 바뀌었을 수 있으니 도구를 다시 호출)" 한 줄을 붙임. 공백·문장부호·대소문자·Q 번호·끝의 "요/줘/주세요" 만 무시하고 완전히 같을 때만, 그 질문의 답이 도구 답(표·KB·도구 이름)이었을 때만. 인사·감사·자기소개와 "나머지 보여줘" 류는 제외 |
| `TOOL_HINT` | 켬 | (10-23 추가) 해결·조치·방법("방법론" 제외)·절차·"어떻게 해/고치"·how to/fix 질문, 또는 영어 오류 문구(라틴 낱말 4개 이상 + error·fail·unable·cannot·no more·denied·timeout·not responding·invalid·refused 같은 오류 낱말)가 든 질문에 "(이 질문은 도구로 답함: 오류·해결은 KB 검색, 로그 줄은 로그 도구, 알림은 Operations. 앞 답이나 기억으로 KB 를 쓰지 않음)" 한 줄. 영어 오류 문구라도 로그 검색 낱말(줄·로그·찾아·검색·들어간)이 있으면 붙이지 않음(해결 낱말이 있으면 붙임). 인사·잡담, "나머지 보여줘" 류, 다른 힌트가 붙는 질문에는 붙이지 않음 |
| `STALE_DATA_HINT` | 켬 | (11-10 추가) 앞 답의 표·차트·KB 를 줄여 보낸 채팅에서, 다른 힌트가 붙지 않은 질문에 "(앞 답의 표와 수치는 이 대화에 남아 있지 않음: 값·목록·규칙은 이번에 도구를 호출해 받은 것만 답함. 기억으로 표를 다시 만들지 않음)" 한 줄. 159 에서 11턴 대화를 다시 돌렸을 때 "… 용량을 가장 많이 차지하고 있는 개체는?" 과 "DFW 룰 확인해줘" 가 도구 호출 없이 지어낸 표로 답했다(게이트웨이 journal 에 CALL 없음). 인사·잡담, "나머지 보여줘" 류, 다른 힌트가 붙는 질문에는 붙이지 않음 |
| `FOLLOWUP_HINT` | 켬 | 주제 없는 짧은 후속 질문("잠금 해제 방법")에 앞 질문을 붙여 넘김 |
| `FOLLOWUP_MAX_CHARS` | 25 | 후속 질문으로 볼 최대 글자 수 |
| `FORCE_TOOL_CHOICE` | 끔 | (실험) `tool_choice=required`. PAIS 가 받는지 쇼 뒤에 시험 |

"나머지 보여줘" 류("나머지도 보여줘", "나머지 알려줘", "다음 페이지", "계속", "더 보여주세요")는 **앞 대화 없이** 그 질문과 "도구를 request=\"나머지 보여줘\" 로 한 번 호출하고 그 결과만 답함" 한 줄만 넘긴다(2026-11-18, BRCM-MCP #728). 앞 답들이 줄임 표시("(표 N행 생략 …)")로 남은 긴 채팅에서 모델이 그 꼴을 흉내 내 도구 없이 "나머지" 를 지어 냈다(159 10문 채팅에서 간트 뒤 3번 중 3번, 게이트웨이 journal 에 CALL 없음 — 새 채팅에서는 매번 불렀다). 어느 목록을 이을지는 게이트웨이(`Turn.last_product`)와 제품이 기억하므로 모델에게 앞 대화가 필요 없다. 새 Valve 는 두지 않았다(코드를 바꿀 때 저장된 Valve 가 비는 것을 피함) — `HISTORY_MODE=full` 이면 전처럼 대화 전체. 화면의 질문은 바뀌지 않는다.

같은 채팅에서 앞 표를 그대로 반복하거나 없는 행을 지어 붙이던 문제(BRCM-MCP #57 3절, F2 Q4)는 위 두 Valve 로 막는다.
앞 표의 값(이름 첫 열 몇 개 말고)이 모델에게 보이지 않으므로 표 값을 다시 물으면 도구를 불러야 한다. 두 Valve 를 끄면 10-22 이전 동작과 같다.

질문 전체를 백틱(`…`, ```…```)이나 따옴표로 감싸 보내면, 안이 질문 꼴(방법·해결·알려·보여·찾아·?)일 때만 껍데기를 벗겨 넘긴다(10-23, 백틱으로 감싼 오류 문장에 도구 호출 없이 지어낸 KB 답이 나왔다). 따옴표만 친 로그 문구(`"Update virtual NIC"`)와 문장 안 일부만 따옴표인 것은 그대로다. 펜스 첫 줄은 bash·sh·python·json·yaml·text·console·powershell 같은 언어 이름일 때만 뺀다. 잡담 판정은 메시지 전체가 짧은 인사·감사·자기소개일 때만이다 — "안녕하세요, … 해결 방법" 은 인사를 떼고 판단하고, "감사 로그" 는 잡담이 아니다. 잡담에는 어떤 힌트도 붙지 않는다.

### Open WebUI 작업(제목·후속 질문 칩)은 파이프가 직접 답한다 (2026-10-23, BRCM-MCP #64)

Open WebUI 는 답이 끝나면 제목·후속 질문 칩·태그를 만들려고 **작업 모델**을 한 번 더 부른다. 작업 모델을 따로
정하지 않으면 지금 채팅의 모델, 곧 이 파이프(→ PAIS 에이전트)가 불려서, 아무도 치지 않은 문장으로 도구가
불렸다("현재 발생 중인 주요 장애 …", 159 10-23). 칩도 서버가 준 "이어서 물어볼 만한 것" 과 달랐다.

- Valve `LOCAL_TASKS`(기본 켬): 작업 요청은 PAIS 를 부르지 않고 파이프가 답한다.
  - 후속 질문 칩 = 마지막 답의 `이어서 물어볼 만한 것:` 아래 `- ` 줄 **그대로**(최대 `FOLLOWUP_MAX_CHIPS`, 기본 5).
    그 목록이 비어 있고 `관련:` 목록만 있으면 그것을 쓴다.
  - 답에 `이어서 보려면 '나머지 보여줘'` 또는 `… '나머지 보여줘' 로` 가 있으면 `나머지 보여줘` 를 맨 앞에.
    `문서의 끝입니다.` 로 끝난 답에는 `나머지 보여줘` 칩을 두지 않는다. 목록이 없는 답은 칩 없음.
  - 제목 = 첫 질문(40자까지). 태그·검색어·이모지·자동완성은 빈 값.
- Open WebUI 설정(관리자 패널 → 설정 → 인터페이스):
  - **후속 질문 생성(Follow Up Generation) 켜기.**
  - **작업 모델(Task Model, 외부)은 비워 두거나 이 파이프 모델로.** 다른 모델을 고르면 파이프를 거치지 않으므로,
    그때는 BRCM-MCP #64 의 Follow Up Generation Prompt 를 붙여 넣는다.
  - 제목 생성·태그 생성은 켜 두어도 된다(파이프가 PAIS 없이 답함).
  - 사용자마다 설정 → 인터페이스 → **Follow-Up Auto-Generation**(기본 켬)도 켜져 있어야 칩이 보인다.
- 동작 확인: Open WebUI 로그에 `pais pipe: Open WebUI task follow_up_generation answered locally` 가 찍힌다.
  이 줄이 없으면 작업 모델이 다른 모델로 정해져 있는 것이다.
- 칩은 서버의 `next` 가 아니라 **모델이 답에 옮겨 쓴 목록**이다. 모델이 문장을 바꿔 쓰면 칩도 그 문장이 된다.
  URL 이 든 `관련:` 줄(KB 제목·링크)은 칩으로 만들지 않는다.

### 답 본문의 "이어서 물어볼 만한 것" 은 숨기고 칩으로만 (2026-10-24)

칩이 켜지면 같은 문장이 답 끝 목록과 칩에 두 번 보였다. Valve `HIDE_NEXT_LIST`(기본 켬, `LOCAL_TASKS` 와 함께):

- 파이프가 에이전트 답에서 `이어서 물어볼 만한 것:` 제목과 그 아래 `- ` 줄을 빼고 Open WebUI 에 넘긴다(스트리밍도 줄 단위로).
  빼낸 줄은 채팅마다(`chat_id`) 메모리에 두었다가 그 채팅의 후속 질문 칩으로 쓴다. 에이전트·서버·지시문은 그대로라
  PAIS Playground(157) 에는 목록이 계속 보인다.
- `이어서 보려면 '나머지 보여줘'`, `나머지 N개는 …` 같은 안내 줄은 본문에 남는다(칩의 맨 앞 "나머지 보여줘" 도 그대로).
- 기억은 파이프 프로세스 메모리라 Open WebUI 를 다시 띄우면 그 전 답의 칩은 다시 만들어지지 않는다(새 답부터 정상).
- `brcm-setup ask --webui` 의 결과 파일에도 목록이 빠진다. 목록까지 보려면 Valve 를 잠시 끄거나 tool 모드(`brcm-setup ask <tool>`)로 본다.

## `static/custom.css` (159 화면 손질)

마크다운으로는 열 폭도 그림 크기도 적을 방법이 없어서, 그 둘만 화면 쪽 CSS 로 둔다.
현재 두 규칙이다 — 간트 차트를 답변 영역 폭에 맞춤(BRCM-MCP #304), 두 열 표의 첫 열을
30% 로(#282). 왜 그렇게 했는지와 실측값은 파일 안 주석에 있다.

**159 는 k8s 다**(namespace `open-webui`, **StatefulSet** `open-webui`, 파드 `open-webui-0`).
진입 HTML 은 `app.html` 이 아니라 **`/app/build/index.html`** 이고, 그것이
`/static/custom.css` 를 참조한다.

**`custom.css` 는 파드 안에 두 군데 있고, 서빙되는 것은 백엔드 쪽이다**(2026-11-05
실측, 여기서 한 번 틀렸다):

```
/app/backend/open_webui/static/custom.css   <= 이것이 /static/custom.css 로 나간다
/app/build/static/custom.css                <= 프론트 빌드 산출물. 넣어도 아무 일이 없다
```

`main.py` 의 `app.mount('/static', StaticFiles(directory=STATIC_DIR), name='static')`
가 그렇게 한다. 빌드 쪽에 3,362바이트를 넣었는데
`curl localhost:8080/static/custom.css` 가 `status=200 bytes=0` 을 돌려주어
알았다 — 브라우저 캐시도 서비스 워커도 아니었고, 시크릿 창에서도 똑같이 안 먹었다.

시험(파드가 재시작되면 사라진다):

```bash
kubectl -n open-webui cp static/custom.css \
    open-webui-0:/app/backend/open_webui/static/custom.css
kubectl -n open-webui exec open-webui-0 -c open-webui -- \
    curl -s -o /dev/null -w '%{http_code} %{size_download}\n' \
    http://127.0.0.1:8080/static/custom.css      # 200 3362 이어야 한다
```

영구(ConfigMap 을 `subPath` 로 그 파일 위에 마운트):

```bash
kubectl -n open-webui create configmap brcm-custom-css     --from-file=custom.css=static/custom.css --dry-run=client -o yaml | kubectl apply -f -
kubectl -n open-webui rollout restart statefulset/open-webui
```

`subPath` 마운트는 ConfigMap 을 고쳐도 자동 반영되지 않는다 — 바꿀 때마다
`create configmap … | kubectl apply` 뒤 `rollout restart` 다. 되돌리기는 마운트를
빼고 `rollout restart` 한다.

적용 뒤 브라우저를 **강력 새로고침**해야 보인다. 파일 이름은 그대로 두어야 한다 —
`index.html` 이 그 경로를 참조한다.

159 는 다시 올릴 때가 있다. 그때 이 파일이 파드 안에만 있으면 조용히 사라지므로
저장소에 둔다.
