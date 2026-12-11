# omo-tool-fold

[English](README.md) | 한국어

도구 출력이 접힌 상태일 때(TUI 기본값, Ctrl+O로 전환) 도구 호출 하나를 한 줄로 줄여 보여 주는 OMO(senpi) 확장입니다. 각 줄에는 도구 이름과 한 일이 나오므로, 긴 세션도 상자 더미가 아니라 로그처럼 읽힙니다. Ctrl+O로 펼치면 모든 도구가 원래 전체 출력을 그대로 보여 줍니다. 숨긴 사고가 끝나면 `Thought:` 줄이 남지 않고, 연달아 부른 대상 도구(eval, edit, todo, 터미널 제어, 스레드 영수증 등)는 짧은 묶음 하나로 보입니다. 질문, 이미지, 원래 표시를 유지하는 도구는 자기 카드로 계속 보이고, 실패한 호출은 따로 `✗` 줄 하나로 보입니다. 내 메시지는 파란 기운, 도구 상자는 거의 흰색으로 바꾼 밝은 테마 `grok-day-focus`도 함께 들어 있습니다.

## 화면에 보이는 것

```
eval js ✓ Read config files and list extension folder
edit extension/tool-fold.ts (+12/-3)
apply_patch 2 files (+15/-4)
todo done: A 확인
web_search bun webview screenshot
write .omo/drafts/fold-b.txt
memory insert notes/a.md
```

실행 중인 eval 셀은 `✓` 자리에 상태 단어(예: `running`)가 나옵니다. 나머지 접히는 도구는 실행 중일 때 끝에 ` …`가 붙습니다.

연달아 부른 접히는 도구는 한 묶음으로 보입니다. eval만 있으면 짧은 형태를, 여러 도구가 섞이면 도구별 개수를 보여 줍니다.

```
• Ran 3 evals
  └ js ✓ 저장소 상태 확인
    js ✓ 스킬 읽기
    py ✓ 데이터 분석

• Ran 4 tools · eval 1 · edit 2 · write 1
  └ eval js ✓ 설정 확인
    edit extension/tool-fold.ts (+12/-3)
    edit README.md (+4/-1)
    write notes/plan.md
```

앞뒤에 eval이 없는 eval 하나는 위 첫 줄처럼 그대로 한 줄입니다.

## 설치

```sh
omo install git:github.com/yjacket/omo-tool-fold
```

omo가 저장소를 `~/.omo/agent/git/github.com/yjacket/omo-tool-fold`에 클론하고 `~/.omo/agent/settings.json`의 `packages`에 등록합니다. 실행 중인 세션에서 `/reload`를 입력하세요.

**업데이트:** `omo update --extensions`는 git으로 설치한 확장을 모두 업데이트합니다. 이 확장만 올리려면 `omo update --extension git:github.com/yjacket/omo-tool-fold`를 실행합니다. 실행 중인 세션은 `/reload` 뒤나 새 세션에서 바뀐 내용을 씁니다.

테마 `grok-day-focus`는 패키지에 함께 들어 있습니다. 쓰려면 `~/.omo/agent/settings.json`에 다음을 넣습니다.

```json
"theme": "grok-day-focus"
```

예전 복사 스크립트로 설치했다면 `~/.omo/agent/extensions/tool-fold.ts`와 `~/.omo/agent/themes/grok-day-focus.json`을 지우세요. 남겨 두면 패키지와 함께 로드됩니다.

**제거:** `omo remove git:github.com/yjacket/omo-tool-fold`를 실행하고 `/reload` 하거나 omo를 다시 시작합니다. reload 때 확장이 디스패치 대상을 비우므로 원래 표시로 돌아갑니다. 이 경로는 테스트로 확인했고 실제 세션에서는 확인하지 않았습니다. 테마를 바꿨다면 `"grok-day"`로 되돌리세요.

## 접히는 도구와 접히지 않는 도구

- **eval:** `eval js ✓ <셀 summary 첫 줄>`. 실패한 실행은 다른 실패한 호출처럼 접힙니다(아래). 취소되거나 상태를 알 수 없는 셀은 원래 상자를 그대로 보여 줍니다.
- **edit:** `edit <cwd 기준 경로> (+추가/-삭제)`.
- **apply_patch:** `apply_patch <cwd 기준 경로 또는 N files> (+추가/-삭제)`. 실제 적용 결과의 줄 수를 보여 줍니다. 부분 실패나 미리보기 데이터가 없는 결과는 원래 출력을 유지합니다.
- **todo:** 혼자 있을 때는 제목 줄만 그립니다. 예: `todo done: A 확인`. 묶음 안에서도 같은 제목을 씁니다. 전체 목록은 `/todo` 명령과 입력창 아래 todo 위젯에서 볼 수 있습니다.
- **다음 27개 도구**는 `<tool> <verb> <target>` 형태로 접힙니다: web_search, webfetch, write, memory, look_at, powershell, bash_output, tool_search, task, task_output, task_send, task_cancel, team_create, team_delete, task_create, task_get, task_list, task_update, create_goal, update_goal, get_goal, lsp_diagnostics, lsp_goto_definition, lsp_find_references, lsp_symbols, lsp_prepare_rename, lsp_rename.
- **bash, glob과 MCP 도구 여섯 개**도 접힙니다: `bash`, `glob`, `mcp__ast_grep_rewrite`, `mcp__ast_grep_scan`, `mcp__ast_grep_search`, `mcp_context7_query-docs`, `mcp_context7_resolve-library-id`, `mcp_grep_app_searchGitHub`. `bash`는 `powershell`과 같은 셸 줄을 쓰고, MCP 줄은 원래 미리보기 문구를 유지합니다. `bash`는 정의에 `renderCall`과 `renderResult`가 모두 있을 때만 접히며, 현재 터미널 `bash`에는 두 슬롯이 없어 카드가 원래대로 남습니다.
  - verb는 `op`, `action`, `command` 인자가 짧은 한 단어일 때 그 값입니다.
  - target은 `task_summary`, `description`, `summary`, `query`, `url`, `objective`, `goal`, `prompt`, `message`, `command`, `file_path`, `path`, `filePath`, `pattern`, `name`, `task_id`, `to`, `bash_id`, `status`, `reason` 가운데 처음 나오는 인자의 비어 있지 않은 첫 줄입니다. 경로는 cwd 기준으로 줄여 보여 줍니다.

**묶음 전용 구성원(22개).** 렌더러를 바꾸지 않습니다. 혼자 있는 카드는 원래 도구가 그리는 그대로입니다. 두 개 이상 연달아 오면 묶음에 계산된 요약 줄이 나오고, 펼치면 원래 카드가 나옵니다. 대상은 kill_bash, monitor, schedule_wakeup, schedule_prompt, workflow, workpool, thread_create, thread_list, thread_read, thread_send, thread_interrupt, thread_handoff, thread_rename, thread_set_model, thread_set_reasoning, thread_bind, thread_unbind, thread_rebind, thread_bindings, thread_report, thread_outbox, thread_outbox_ack입니다. 모양 검사를 통과해야 합니다: `monitor`는 action 없는 등록만(카드에 renderCall만 있음), 스레드 도구는 ok 결과만 묶이며 rearm, 사람 입력, 질문/답변, 오류, 알 수 없는 모양은 원래대로 남습니다.

**원래 표시 유지(18개).** bash_input, bash_resize, read, grep, find, ls, request_user_input, ask_user_question, generate_image, read_video, show_html_page, computer, omo_browser_bridge, $web_search, onboarding_session_history, onboarding_understand, onboarding_memory_apply, thread_answer입니다. read/grep/find/ls는 senpi 탐색 묶음이 맡고, 결정 카드는 보여야 하며, 미디어와 지원하지 않는 모양은 원래 렌더러를 유지합니다. renderCall만 있는 비활성 MCP 스텁도 원래대로 남습니다.

이것이 유한한 범위입니다. 관찰된 카탈로그 79개 중 61개가 조건부 대상(렌더러 39개 + 묶음 전용 22개)이고 18개는 원래 표시를 유지합니다. 앞으로 OMO 업데이트로 추가되는 도구를 모르는 채로 접지 않으며, 와일드카드나 접두사로 이름을 받지 않습니다.

**실패한 호출.** 위에서 자기 렌더러가 있는 도구의 결과가 오류이면(`result.isError`, `details.isError` 또는 렌더 컨텍스트의 `isError`) `✗ <tool> · <오류 첫 줄>`로 접힙니다. 예: `✗ eval · ReferenceError: dcli is not defined`. `✗`는 빨간색이고, 색이 없어도 실패를 표시합니다. eval의 오류 줄은 eval이 오류 메시지를 두는 셀 출력의 마지막 줄입니다. 다른 도구는 `SomethingError: ...`나 `error: ...` 모양의 첫 줄이고, 없으면 출력의 비어 있지 않은 첫 줄입니다. 텍스트가 없으면 `✗ <tool>`만 나옵니다. task의 `details.snapshot.status`가 실패, 취소, 알 수 없는 상태여도 실패로 봅니다. Ctrl+O로 원래 전체 출력을 봅니다. eval의 peek, stop, list 호출과 현재 터미널 `bash`(렌더러 슬롯 없음)는 원래 오류 상자를 유지하고, 혼자 있는 묶음 전용 카드는 원래 도구가 그리는 그대로입니다.

이미지 같은 비텍스트 내용, 취소되거나 상태를 알 수 없는 eval, 일부 헝크가 실패한 apply_patch, 알 수 없는 필수 모양은 원래대로 남습니다.

## 끝난 사고 줄

- 숨긴 사고가 끝나면 아무 줄도 남지 않습니다. `Thought: 1ms`도, 빈 줄도 없습니다.
- 사고가 아직 진행 중이면 `Thinking...` 표시는 그대로 있습니다.
- Ctrl+T(사고 보기)를 누르면 라벨과 본문이 전처럼 보입니다.
- 줄이 없어졌으니 사고 줄 하나를 클릭해서 여는 기능도 없어졌습니다. Ctrl+T를 쓰세요.

## 연속 도구 묶음

- 위의 대상 도구는 접힌 표시가 이 확장의 한 줄일 때 묶음에 들어갈 수 있습니다. todo와 묶음 전용 22개도 포함되며, 묶음 전용 카드는 두 개 이상의 묶음 안에서만 요약됩니다. 실패한 호출은 묶음을 끝내고 자기 `✗` 줄로 남습니다. 일부 헌크가 실패한 apply_patch, 취소되거나 상태를 알 수 없는 eval은 묶음을 끝내고 원래 상자를 그대로 보여 줍니다. eval의 peek, stop, list 호출, 질문, 답변, 미디어, 원래 표시 도구도 묶음을 끝냅니다.
- 사이에 숨긴 사고만 있는 어시스턴트 단계가 끼어도 묶음은 이어집니다.
- 원래 표시로 남는 도구(read, grep, find, ls, ask_user_question, 미디어, MCP 스텁 등)가 나오면 묶음이 끊깁니다.
- 백그라운드 셸 영수증(details.background와 bash_id)은 `background <id>`로 표시됩니다. 작업이 시작되었다는 뜻이며 끝났다는 뜻이 아닙니다.
- Ctrl+O를 누르거나 머리 줄을 클릭하면 머리 줄 아래에 원래 상자들이 나옵니다. 한 번 더 하면 다시 접힙니다. 이 동작은 바뀌지 않았습니다.
- 아직 실행 중인 구성원이 있거나 그 영수증이 끝나지 않은 작업을 보고하면(상태가 `complete`가 아닌 구성원), 머리 줄에 스피너가 돌고 `Running N evals`(섞인 묶음은 `Running N tools · ...`)로 바뀝니다. 다른 구성원이 모두 정리된 세션이어도 마찬가지입니다. 예를 들어 armed 상태의 monitor, scheduled 상태의 wakeup, queued 또는 in-flight 상태의 예약 프롬프트, queued 상태의 workflow 전송이나 아직 완료되지 않은 workflow 실행, queued/open/closing 상태의 workpool, new_turn/steer/follow_up/queued_offline 상태의 스레드 전달(omo 5.1.106 이전은 steered/started/queued)이 있습니다. 완료 확인은 `Ran`으로 표시됩니다. 예를 들어 중지된 wakeup이나 실행 중이 아니던 취소된 예약 프롬프트입니다. 그 줄에는 `py running 데이터 분석`이나 `monitor armed <id> ...`처럼 상태 단어가 나옵니다. 백그라운드 셸 실행 줄은 작업을 시작했다는 사실만 기록하며 끝났다는 뜻이 아니고, 그 자체로 머리 줄을 `Running`으로 만들지 않습니다.
- 줄 수 제한은 없습니다.

## 숨기는 알림

도구 출력이 접힌 상태에서는 다음 두 대화 기록 알림을 아예 숨깁니다.

- Kibitzer 회상 넛지(`✦ Kibitzer !` / `✦ <무작위 도입 문구> — <메모리 경로>`).
- goal 캐시 워밍 알림(`⚡ Cache-warm wait …` / `⚡ Cache-warm wake …`).

Ctrl+O를 누르면 원래 모습 그대로 다시 보입니다. 프롬프트 캐시 MISS 알림과 그 밖의 알림은 계속 보입니다. 숨김은 화면에 그릴 목록만 바꾸며, 저장된 항목과 `chatContainer.children`은 그대로 둡니다.

## 테마

`grok-day-focus`는 senpi 내장 `grok-day` 테마를 복사해서 값 네 개만 바꾼 것입니다.

| 토큰 | grok-day | grok-day-focus | 효과 |
|---|---|---|---|
| `userMessageBg` | `#e8e8e8` | `#d6e4ff` | 내 메시지에 파란 기운 |
| `toolPendingBg` | `#e8e8f0` | `#f7f8f9` | 거의 흰색 |
| `toolSuccessBg` | `#e8f0e8` | `#f7f8f9` | 거의 흰색 |
| `customMessageBg` | `#ede7f6` | `#f7f8f9` | 알림 상자 거의 흰색 |

`toolErrorBg`는 그대로라서 오류 상자는 계속 빨갛습니다. 되돌리려면 `~/.omo/agent/settings.json`에서 `"theme": "grok-day"`로 바꿉니다.

## 동작 방식과 안전장치

senpi에는 다른 확장이 만든 도구의 그리기 방식을 바꾸는 공개 API가 없습니다. 그래서 이 확장은 `@code-yeongyu/senpi`에서 가져온 `AgentSession.prototype.getToolDefinition`(TUI가 도구 렌더러를 찾을 때 쓰는 조회 함수)을 감쌉니다. 한 줄은 `@earendil-works/pi-tui`의 `TruncatedText`로 그립니다. 둘 다 내부 구현이며, 동적으로 import하고 존재 여부를 확인한 뒤 씁니다.

새 기능은 다음 접점을 더 씁니다. 각각 따로 존재 여부를 확인합니다.

- `AssistantMessageComponent.prototype.reconcileRenderDescriptors`: 끝난 사고 줄을 숨깁니다.
- `InteractiveMode.prototype.createToolExecutionComponent`: 이걸 거쳐 대화 기록 컨테이너의 `project()`에 닿고, 거기서 숨길 알림을 거른 뒤 대상 도구 호출을 묶습니다. 둘 다 화면에 그릴 목록만 바꿉니다. `chatContainer.children`과 저장된 결과는 건드리지 않습니다.
- `InteractiveMode.prototype.setToolsExpanded`: Ctrl+O 전환 뒤 표시용 컨테이너의 기록 범위를 초기화합니다. 긴 출력을 펼쳤다가 접어도 요약 줄이 표시 범위 밖으로 밀려 사라지지 않습니다. Claude와 Codex에 똑같이 적용되며 원본 카드와 저장된 메시지는 그대로 둡니다.

안전장치:

- 업데이트 후 둘 중 하나라도 없으면 아무것도 하지 않고 세션 시작 때 경고 한 줄만 띄웁니다: `tool-fold 꺼짐 (<reason>). 도구 표시는 원래대로 보입니다.`
- 새 접점만 없으면 그 부분만 꺼지고 경고 한 줄이 뜹니다: `tool-fold 일부 꺼짐 (<부분>: <이유>). 그 부분은 원래대로 보입니다.`
- 렌더 호출은 전부 감싸 두었습니다. 예외가 나거나 데이터 모양이 예상과 다르면 원래 렌더러로 넘깁니다.
- 저장된 도구 결과는 절대 바꾸지 않습니다. 표시만 바꿉니다.
- 원래 렌더러를 부르기 전에 `context.lastComponent`에서 자기 한 줄 컴포넌트를 치웁니다. edit의 원래 `renderResult`가 `lastComponent.detachAll()`을 호출하기 때문에, 이걸 안 하면 Ctrl+O에서 죽습니다.
- `renderShell: "self"`인 도구(edit, memory)는 줄이 맞도록 왼쪽에 한 칸 여백을 줍니다.

재시작 없는 업데이트: 프로토타입 훅은 프로세스당 한 번만 설치되고(`Symbol.for("omo.tool-fold.hook.v2")`), 항상 `globalThis[Symbol.for("omo.tool-fold.impl.v2")]`로 디스패치합니다. 이 값은 파일을 읽어 들일 때마다 새로 바뀝니다. `session_shutdown`의 reason이 `reload`이면 자기 impl을 비웁니다. senpi는 전역 extensions 폴더의 파일이 바뀌면 세션의 다음 유휴 시점에 핫 리로드하고(작업 중인 세션은 기다림), `/reload`로 바로 할 수도 있습니다. 실제로 확인한 결과, 예전 사본을 돌리던 omo 프로세스가 파일 교체 후 새 사본으로 넘어갔고 기존 대화 기록도 접힌 모양으로 다시 그려졌습니다.

## 한계와 테스트한 버전

- senpi 내부 구현에 기대고 있어서 OMO 업데이트로 꺼질 수 있습니다. 그때는 위 경고가 뜨고 원래 표시로 돌아갑니다.
- 사고 줄 숨김과 eval 묶음이 쓰는 접점도 senpi 내부 구현입니다. 그쪽이 바뀌면 해당 부분만 꺼집니다.
- senpi 테마 파일은 필수 색상 토큰을 전부 정의해야 합니다. OMO 업데이트로 필수 토큰이 늘면 `grok-day-focus`가 로드되지 않을 수 있습니다. 죽지 않고 건너뛸 것으로 보지만 확인하지는 않았습니다. 고치려면 설치된 senpi에서 새 `grok-day.json`을 복사해 값 네 개를 다시 바꾸면 됩니다.

테스트 환경: OMO 바이너리 5.1.12 (npm `omo-ai` 5.1.17, `@code-yeongyu/senpi` 2026.10.8), Windows 11, Bun 1.4.2.

사고 줄 숨김과 eval 묶음 테스트 환경: `@code-yeongyu/senpi` 2026.10.13 (npm `omo-ai` 5.1.33), Windows 11, Bun 1.4.2. 실제 senpi 컴포넌트와 격리된 재생으로 확인했고, 사용자의 실제 세션에서는 확인하지 않았습니다.

## 개발

git worktree에서 브랜치를 만들어 작업하고 `master`로 PR을 엽니다. 기본 브랜치는 보호되어 있어서 `test` 체크(CI가 windows-latest에서 `bun run test` 실행)를 통과한 PR로만 바뀝니다. 직접 push, force push, 브랜치 삭제는 막혀 있습니다.

로컬에서 테스트 돌리기:

```sh
bun install   # 필요하면
bun test
```

가짜 senpi, pi-tui 모듈(`bun:test`의 `mock.module`)을 상대로 렌더러 테스트를 돌립니다. 테스트마다 `?case=<random>` 쿼리로 확장을 새로 import합니다. 실제 omo 세션은 쓰지 않습니다.

실제 TUI 확인은 격리해서 합니다. 실제 `~/.omo`를 쓰지 말고, 임시 폴더 아래에 HOME, USERPROFILE, APPDATA, LOCALAPPDATA와 `OMO_`/`PI_`/`SENPI_CODING_AGENT_DIR`을 따로 잡습니다. QA 스크립트와 격리 방법은 [CLAUDE.md](CLAUDE.md)에 있습니다. 작업 트리를 내 omo에서 잠깐 확인할 때는 `omo install <클론 경로>`를 써도 되지만, 확인이 끝나면 git 설치로 되돌립니다.

`.omo/` 작업 산출물(증거, 스크린샷)이나 토큰, 내부 호스트 이름은 커밋하지 않습니다.

## 라이선스

MIT. [LICENSE](LICENSE) 참고.
