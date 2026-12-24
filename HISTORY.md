# 변경 이력 (Patch Notes)

이 저장소(Open WebUI 에 올려 쓰는 PAIS 파이프·정적 파일·배포 패키지)의 변경을 날짜 역순으로 적는다.
PR 번호는 이 저장소의 것이고, `BRCM-MCP #N` 은 원인이 된 BRCM-MCP 이슈·PR 이다.
파이프 버전은 `functions/pais_multi_agent_pipe.py` 머리말의 `version:` 이다.

---

## 2026-12-24 — pipe v0.2.5: 긴 이름이 든 목록 뒤의 빈 답 (BRCM-MCP #1154·#1198)

- 앞 답의 표를 줄일 때 남기는 이름을 표마다 100자까지로 제한한다. 앞에서부터 온전한 이름만 남기고 나머지는 "외 N개" 다. 첫 이름은 길어도 남기고, 되풀이된 이름은 한 번만 센다.
- 목록의 뒤쪽 이름을 "그 VM" 으로 가리키는 이어 묻기는 잃을 수 있다.
- Valves 는 바뀐 것이 없다.

## 2026-12-23 — pipe v0.2.4: 짧아진 KB 번호, 연결 실패 안내 (BRCM-MCP #1157·#1184·#1185)

- 출처 줄의 KB 번호에서 자리가 빠지거나 더해진 것(KB 44065 → 440685)도 링크의 번호에 맞춘다. 지금 질문이 "KB N" 으로 말한 번호도 아는 번호로 센다.
- 도구가 MCP 서버에 연결하지 못해 답이 "All connection attempts failed" 뿐이면 값을 읽지 못했다는 문장으로 바꾸고, 짧은 답에 그 문구가 섞였으면 아래에 안내 한 줄을 붙인다.

## 2026-12-23 — pipe v0.2.3: 출처 번호 맞춤, 잘린 답 안내, 빈 답 줄이기 (BRCM-MCP #1157·#1153·#1176)

0.2.2 는 이 저장소에 올리지 않았고, 그 내용이 이번에 함께 들어온다.

- **0.2.3** 출처 줄("KB N · … /article/M")의 두 번호가 한두 자리 다르면 라벨을 링크의 번호(앞 답에 나온 번호)에 맞춘다. 출력 한도에 잘린 답은 끝에 그렇다고 적는다. `max_tokens` 를 줄일 때 지금 질문의 길이도 센다.
- **0.2.2** 상태 200 인 답 안에 온 오류를 버리지 않고 이유로 보인다. 앞 대화가 있으면 `FORWARD_FALLBACK` 의 `max_tokens` 를 그만큼 줄여 보낸다(둘째 질문부터 빈 답이 나오던 것). 오류 본문의 일반 문장("Bearer token is missing" 등)은 가리지 않는다.
- Valves 는 바뀐 것이 없다. BRCM-MCP `release/public` 사본과는 랩 기본값·주석 몇 줄만 다르다.

---

## 2026-12-22 — pipe v0.2.1: 토큰·비밀번호 가림, API 토큰 만료 안내, AUTH_MODE 허용 목록 (BRCM-MCP #1143)

- 오류 문구·로그에서 `Bearer` 값과 파이프가 아는 비밀값(PAIS_API_TOKEN·OIDC_PASSWORD·OIDC_CLIENT_SECRET·캐시 토큰)을 가린다. 줄바꿈 등이 섞인 토큰은 요청 전에 "허용되지 않는 문자" 로 막는다(전에는 httpx 예외 문구에 토큰 전문이 실렸다).
- `AUTH_MODE=api_token` 에서 401 은 "PAIS API 토큰이 만료되었거나 폐기되었습니다 — 새로 발급해 PAIS_API_TOKEN 을 바꾸세요" 로 말하고 다시 보내지 않는다.
- `AUTH_MODE` 는 허용 목록(빈 값·authentik·oidc / api_token 과 별칭). 모르는 값은 오류다.
- 기본(authentik) 모드의 동작·문구는 0.2.0 과 같다. BRCM-MCP `release/public` 사본(a1630f8)과는 랩 기본값·주석 몇 줄만 다르다.
- 관리자 결정(BRCM-MCP #1142, 12-22): 랩은 Authentik OIDC 와 API 토큰 둘 다 유지, 고객사 구축은 OIDC 없는 방법을 기본 제안하고 Broadcom 권고는 OIDC 사용이라고 고지.

---

## 2026-12-21 — 배포 패키지 목표를 Open WebUI 0.14.3 으로, 빌트인 계정 새 설치 절차 (#13)

- `deploy/` 의 기본 목표를 **0.13.3(차트 18.0.0) → 0.14.3(차트 19.3.0)** 으로 바꿨다(`00-env.sh`, `make_bundle.sh`, `03-make-values.py` 기본 태그, 시험).
- 근거를 다시 확인: 차트 18.0.0 ↔ 19.3.0 기본 values 키 차이 0개, 0.14.3 소스 태그의 `functions.py`(`__task__`·`__task_body__`)·
  `constants.py`(`follow_up_generation`)·`src/app.html`(`/static/custom.css`)·`config.py`(`OAUTH_*`) 네 군데가 0.13.3 과 같음.
- `deploy/README.md` E절 — OIDC 없이 빌트인 계정만 쓰는 새 설치(12-21 rangers.lab `chat.rangers.lab` 에서 한 그대로): 네임스페이스의
  Pod Security 완화, TLS·세션 키 Secret, values, 첫 관리자·가입 막기, 파이프 API 토큰 모드.
- 0.14 화면 변경(설정 메뉴 위치, 입력창 옆 모델 선택)과 새 VKS 클러스터의 `restricted` 기본값을 "주의" 에 적었다.
- **아직 안 한 것:** 0.10.2 → 0.14.3 제자리 업그레이드(A~C절)는 실장비에서 돌리지 않았다 — 159 에서 먼저.

## 2026-12-21 — 파이프 v0.2.0: PAIS 3.0 built-in 인증(API 토큰) 지원 (#12)

**새 기능**
- Valve `AUTH_MODE`(기본 `authentik`)와 `PAIS_API_TOKEN` 을 더했다. `api_token` 이면 Authentik 없이 PAIS 에서 발급한
  API 토큰을 그대로 `Bearer` 로 보낸다 — PAIS 3.0 을 OIDC 없이 built-in(staticCredentials) 계정으로 세운 환경용.
- 토큰 모드에서 401 이면 재발급을 시도하지 않고 바로 오류를 보인다(정적 토큰의 회수·만료). 토큰이 비어 있으면 모델 목록에
  그 이유를 보인다. 오류 문구는 모드에 맞게("PAIS API 토큰 실패" / "Authentik 토큰 발급 실패").

**호환**
- 기본값이 `authentik` 이라 기존 설치(OIDC)는 코드를 바꿔도 동작이 같다.

**확인**
- 오프라인 시험 6개 추가(`TestApiTokenAuth`) — 전체 61 → 67 통과.
- rangers.lab 새 Open WebUI 0.14.3(차트 19.3.0, 빌트인 계정 전용, 네임스페이스 `openwebui-builtin`, `chat.rangers.lab`)에
  관리자 로그인 세션 API 로 등록 → Valves(`AUTH_MODE=api_token`) → 활성화. PAIS 에이전트 5개가 목록에 뜨고 질문에 답함.

**문서**
- README 에 "PAIS 3.0 built-in 인증 — API 토큰 모드" 절, 이 `HISTORY.md` 추가.

## 2026-12-21 — 배포: Open WebUI 0.10.2 → 0.13.3 air-gap 업그레이드 패키지 (#6)

- `deploy/` 추가: Harbor 푸시(01) → 백업(02) → values 생성(03) → 업그레이드(04) → 검증(05) → 롤백(06), 번들 스크립트.
- 차트 18.0.0 + 이미지 `v0.13.3` 태그 고정, `custom.css` 를 ConfigMap subPath 마운트로, `OFFLINE_MODE=true`.
- 2026-11-09 에 작성되어 열려 있던 PR 을 정리하며 병합했다. 같은 날 목표를 0.14.3 으로 올렸다(위 #13).

## 2026-12-13 — 문서·KB 를 가리킨 질문은 단독 턴 (#11)

- 문서 쪽(p.N)·KB 번호를 가리킨 질문은 앞 대화 없이 보내고 "도구 한 번 호출" 지시를 붙인다 (BRCM-MCP #1046, #1041).

## 2026-12-01 — 영어 후속 질문 머리말도 칩으로 (#10)

- 모델이 머리말을 "Follow-up questions:" 처럼 영어로 바꿔도 후속 질문 칩이 만들어진다 (BRCM-MCP #874).

## 2026-11-19 — '나머지 보여줘' 단독 전송, 빈 답 안내 (#8, #9)

- "나머지 보여줘" 류는 앞 대화 없이 그 질문과 도구 호출 지시만 보낸다 — 줄임 표시를 흉내 내 도구 없이 답하던 것 (BRCM-MCP #728).
- 빈 답이면 빈 말풍선 대신 안내와 이유를 보인다 (BRCM-MCP 데모 C1, #9 를 #8 브랜치에 합쳐 함께 병합).

## 2026-11-10 — 앞 표의 수치는 남아 있지 않음 (#7)

- 앞 답의 표를 줄여 보낸 채팅에서 "수치는 남아 있지 않음 — 도구로 받은 것만 답함" 한 줄(`STALE_DATA_HINT`), 표 머리 줄과
  mermaid 차트 블록도 지운다(`KEEP_TABLE_HEADER` 로 되돌림) (BRCM-MCP #438).

## 2026-11-05 — Advanced Params 전달, custom.css (#4, #5)

- Open WebUI 의 Advanced Params(max_tokens 등)를 PAIS 로 넘긴다(`FORWARD_PARAMS`·`FORWARD_DEFAULTS`·`FORWARD_FALLBACK`,
  400 이면 그 키를 빼고 한 번 재시도) — max_tokens 가 버려지고 있었다 (BRCM-MCP #271).
- `static/custom.css` — 간트 폭·두 열 표 (BRCM-MCP #304, #282).

## 2026-11-02 ~ 11-04 — 추천 질문 칩 다듬기 (#3, #2)

- 추천 질문은 칩으로만 보이고 본문의 중복 목록은 숨긴다. 괄호 설명은 칩에 남기고, 누르면 질문만 서버로 (#3).
- 백틱으로 감싼 추천 질문, 모델이 바꿔 쓴 "이어서" 머리말·페이지 문장도 칩으로 (#2 는 닫고 같은 내용을 main 에 직접 반영).

## 2026-10-30 ~ 10-31 — 따옴표 질문 목록 칩, API 반영 스크립트 (#1)

- 모델이 제 머리말로 쓴 따옴표 질문 목록도 칩으로 (#1).
- `scripts/update_function.py` — Open WebUI API 로 파이프 코드(`content`)만 바꿔 올린다.

## 2026-10-22 ~ 10-24 — 첫 판 (v0.1.0)

- PAIS 의 여러 Agent 를 Open WebUI 모델로 노출하는 manifold 파이프, Authentik OAuth2 password grant 토큰 캐시·자동 갱신.
- 대화 이력 다듬기(`HISTORY_MODE`, `STRIP_TABLES`, `SAME_QUESTION_HINT`, `TOOL_HINT`, `FOLLOWUP_HINT`) — 앞 답의 KB 를 베껴
  도구 없이 답하던 것 (BRCM-MCP #57).
- Open WebUI 작업(제목·후속 질문 칩)은 PAIS 를 부르지 않고 파이프가 직접 답한다(`LOCAL_TASKS`, `HIDE_NEXT_LIST`) (BRCM-MCP #64).
- 오프라인 시험(`tests/test_pipe.py`).
