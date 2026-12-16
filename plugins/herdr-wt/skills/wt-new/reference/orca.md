# Orca — `wt-new` 명령

`HERDR_ENV` 와 `HC_TERMINAL_ID` 가 없고 `ORCA_CLI_COMMAND` 가 있을 때 읽는다. worktree 하나가 Orca **workspace** 하나로 열리고, 에이전트는 기본으로 Orca **채팅**으로 띄운다.

실행 파일은 `ORCA_CLI_COMMAND` 의 값이다. 아래 `orca` 는 그 값으로 바꿔 쓴다. 명령 전체는 `orca skills get orca-cli` · `orca <명령> --help` 가 정본이다. 아래는 이 스킬이 쓰는 것만이다.

## worktree 만들기

에이전트 없이 만든다. 저장소 지침의 생성 직후 할 일을 에이전트보다 먼저 끝내야 하기 때문이다.

```
git -C "<메인 체크아웃>" fetch origin "<base>"
orca worktree create --repo path:"<메인 체크아웃>" --name "<브랜치 슬러그>" \
  --branch "<브랜치>" --base-branch "origin/<base>" --no-parent \
  [--reference <이슈 주소 또는 Jira 키> ...] --json
```

- `--branch` 를 빼지 않는다. 빼면 Orca 가 설정된 접두어(`<사용자>/`)를 붙인 이름을 만든다. 이미 있는 이름이면 Orca 가 숫자를 덧붙이므로, 만든 뒤 응답의 브랜치명을 읽는다
- Orca 는 새 브랜치에 upstream 을 잡지 않는다(1.4.311 에서 쟀다). 추적은 첫 `push -u` 가 제 이름으로 잡는다
- `--base-branch` 를 빼지 않는다. 빼면 Orca 의 「repo default base」를 따른다
- `--name` 은 workspace 이름이자 폴더 이름이다. 브랜치명의 영숫자·`.`·`_`·`-` 밖 문자를 `-` 로 바꿔 짓는다(`fix/mgr135-x` → `fix-mgr135-x`)
- `--no-parent` 는 Orca 의 계보만 끊는다. git base 는 고르지 않는다. 이슈 작업은 지금 workspace 의 자식이 아니므로 붙인다
- 이슈 주소는 `--reference` 로 붙인다. 이슈가 여럿이면 되풀이한다. Jira 키만 넘길 때 사이트가 여럿이면 `--reference-site` 를 함께 준다
- `--activate` 는 붙이지 않는다. 사용자의 화면을 새 workspace 로 옮긴다
- 응답에서 `result.worktree.id`(workspace id, `<repo-id>::<경로>`), `result.worktree.path`, `result.worktree.branch`(`refs/heads/<브랜치>`)를 읽어 둔다. 이 단계는 에이전트를 띄우지 않는다

## 에이전트 띄우기 — 채팅으로 띄운다

```
orca agent launch --worktree path:"<경로>" --agent claude --surface chat \
  --model claude-opus-5-5 [--prompt "<지시>"] [--focus] --json
```

- 기본은 `--agent claude --surface chat --model claude-opus-5-5`(Opus 5.5)다. 저장소 지침에 모델이 있으면 그 값을 쓴다. `--kind codex` 면 `--agent codex` 로 띄우고 `--model` 은 지침에 있을 때만 준다
- `--surface chat` 을 빼지 않는다. 빼면 Orca 앱 설정의 Chat | CLI 선택을 따라 터미널로 열릴 수 있다
- 응답의 `result.outcome.kind` 를 읽는다. `structured` 면 채팅이고, `terminal` 이면 터미널로 떨어진 것이다. 터미널로 떨어졌으면 `result.receipt.detail` 의 이유를 9단계에서 보고한다
- Orca 가 그 에이전트를 채팅으로 열 수 없다고 미리 판정하면 `--surface chat` 을 거부한다. 그때는 `--surface terminal` 로 다시 띄우고 9단계에서 그 사실을 보고한다. worktree 는 이미 만들어져 있으므로 다시 만들지 않는다
- 에이전트 주소는 `result.outcome.sessionId`(Orca session ID)다. 예측하지 않고 응답에서 읽는다
- 응답이 사라지면 오류가 준 `operationId` 로 같은 명령에 `--retry-launch <operationId>` 를 붙여 다시 실행한다. 새 실행으로 다시 띄우지 않는다 — 에이전트가 둘 생기거나 지시가 두 번 들어간다

### 이 환경에서 넘기지 못하는 것

Orca CLI 1.4.311 의 `agent launch --help` 에는 에이전트에 환경변수나 명령 인자를 넘기는 옵션이 없다. 그래서 아래 둘은 적용하지 않고 9단계에서 그 사실을 보고한다.

- claude 의 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`(SKILL 의 「claude 로 띄울 때」). Code Mode 없이 뜬다
- codex 의 `--yolo`(SKILL 의 「codex 로 띄울 때」). 권한은 Orca 의 codex 실행 방식을 따른다

## 첫 지시

Orca CLI 1.4.311 의 도움말에는 **초안 옵션이 없다.** `--prompt` 로 넘긴 글은 바로 제출된다.

- 기본(초안)일 때는 `--prompt` 를 주지 않는다. 이슈 주소는 worktree 를 만들 때 `--reference` 로 이미 붙였다. 사용자가 채팅을 열고 직접 첫 메시지를 쓴다
- `--prompt` 일 때는 SKILL 의 「첫 지시」 골격대로 지은 지시를 `--prompt` 로 넘긴다. 채팅은 긴 지시도 접지 않는다
- 들어갔는지는 `orca agent read <sessionId> --json` 으로 확인한다. `state` 가 `working` 이면 지시가 실행 중이다. `state` 가 없으면 「모른다」이고, 끝났다는 뜻이 아니다

## 포커스

`agent launch` 는 기본으로 포커스를 옮기지 않는다. `옮겨줘` 면 `--focus` 를 붙인다. 옮기지 않았으면 따로 확인할 것이 없다.
