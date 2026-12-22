# Orca — `wt-new` 명령

`HERDR_ENV` 와 `HC_TERMINAL_ID` 가 없고 `ORCA_CLI_COMMAND` 가 있을 때 읽는다. worktree 하나가 Orca **workspace** 하나로 열리고, 에이전트는 기본으로 Orca **채팅**으로 띄운다.

실행 파일은 `ORCA_CLI_COMMAND` 의 값이다. 아래 `orca` 는 그 값으로 바꿔 쓴다. 명령 전체는 `orca skills get orca-cli` · `orca <명령> --help` 가 정본이다. 아래는 이 스킬이 쓰는 것만이다.

## worktree 만들기 — 에이전트와 한 명령으로 만든다

3·5단계를 한 명령으로 합친다. `--agent` 없이 만들면 Orca 가 첫 터미널을 함께 열어, 채팅 옆에 빈 셸 탭이 남는다. `--agent` 를 주면 채팅 탭 하나만 열린다(1.4.311 에서 `orca terminal list` 가 0 개였다).

```
git -C "<메인 체크아웃>" fetch origin "<base>"
orca worktree create --repo path:"<메인 체크아웃>" --name "<workspace 이름>" \
  --branch "<브랜치>" --base-branch "origin/<base>" --no-parent \
  [--reference <이슈 주소 또는 Jira 키> ...] \
  --agent claude --surface chat --model opus \
  [--prompt "<지시>"] [--activate] --json
```

- `--branch` 를 빼지 않는다. 빼면 Orca 가 설정된 접두어(`<사용자>/`)를 붙인 이름을 만든다
- Orca 는 새 브랜치에 upstream 을 잡지 않는다(1.4.311 에서 쟀다). 추적은 첫 `push -u` 가 제 이름으로 잡는다
- `--base-branch` 를 빼지 않는다. 빼면 Orca 의 「repo default base」를 따른다
- `--name` 은 사이드바에 보이는 workspace 이름이자 폴더 이름이다. 브랜치명에서 `<종류>/` 를 떼고 짓는다(`fix/mgr135-x` → `mgr135-x`). 종류까지 붙이면 이름이 길어져 사이드바에서 주제어가 잘린다. 남은 글자 중 영숫자·`.`·`_`·`-` 밖 문자는 `-` 로 바꾼다
- 같은 이름의 workspace 가 이미 있으면 Orca 가 폴더와 **브랜치 이름 둘 다** 끝에 `-2` 를 붙인다(1.4.311 에서 `fix/x` 다음 `feature/x` 를 만들자 `feature/x-2` 가 됐다). 그래서 브랜치명과 경로는 지은 값을 쓰지 않고 응답에서 읽는다
- `--no-parent` 는 Orca 의 계보만 끊는다. git base 는 고르지 않는다. 이슈 작업은 지금 workspace 의 자식이 아니므로 붙인다
- 이슈 주소는 `--reference` 로 붙인다. 이슈가 여럿이면 되풀이한다. Jira 키만 넘길 때 사이트가 여럿이면 `--reference-site` 를 함께 준다
- `--activate` 는 `옮겨줘` 일 때만 붙인다. 사용자의 화면을 새 workspace 로 옮긴다
- 응답에서 `result.worktree.id`(workspace id, `<repo-id>::<경로>`), `result.worktree.path`, `result.worktree.branch`(`refs/heads/<브랜치>`)를 읽어 둔다

### 저장소 지침에 생성 직후 할 일이 있을 때

4단계를 에이전트보다 먼저 끝내야 하므로 나눠 만든다.

1. 위 명령에서 `--agent`·`--surface`·`--model`·`--prompt`·`--activate` 를 빼고 만든다
2. 4단계를 한다
3. Orca 가 함께 연 첫 터미널을 닫는다. 먼저 `orca terminal read --terminal <handle> --json` 으로 빈 셸인지 본다 — 저장소 setup 훅이 띄운 터미널이면 닫지 않는다

   ```
   orca terminal list --worktree id:"<workspace id>" --json
   orca terminal close --terminal <handle> --json
   ```

4. 에이전트를 띄운다. `옮겨줘` 면 `--focus` 를 붙인다

   ```
   orca agent launch --worktree id:"<workspace id>" --agent claude --surface chat \
     --model opus [--prompt "<지시>"] [--focus] --json
   ```

## 에이전트 띄우기 — 채팅으로 띄운다

- 기본은 `--agent claude --surface chat --model opus` 다. 저장소 지침에 모델이 있으면 그 값을 쓴다. `--kind codex` 면 `--agent codex` 로 띄우고 `--model` 은 지침에 있을 때만 준다
- 모델은 버전 번호가 아니라 별칭(`opus`)으로 적는다. 번호를 적으면 새 버전이 나와도 옛 버전으로 뜬다. 특정 버전이 필요한 저장소만 지침에 번호를 적는다
- 별칭으로 띄웠으면 그 별칭이 가리키는 버전을 읽어 9단계에서 보고한다. `agent show` 와 `agent read` 에는 모델이 나오지 않는다(1.4.317 에서 확인했다)

  ```
  orca agent models --agent claude --json | jq -r '.result.models[] | select(.id == "opus") | .resolvedModel'
  ```

- `--surface chat` 을 빼지 않는다. 빼면 Orca 앱 설정의 Chat | CLI 선택을 따라 터미널로 열릴 수 있다
- 결과는 `worktree create` 면 `result.launch`, `agent launch` 면 `result` 아래에 있다. 그 아래 `outcome.kind` 가 `structured` 면 채팅이고, `terminal` 이면 터미널로 떨어진 것이다. 터미널로 떨어졌으면 `receipt.detail` 의 이유를 9단계에서 보고한다
- Orca 가 그 에이전트를 채팅으로 열 수 없다고 미리 판정하면 시작 전에 `--surface chat` 을 거부한다. 그때는 같은 명령을 `--surface terminal` 로 다시 실행하고 9단계에서 그 사실을 보고한다. 다시 실행하기 전에 `orca worktree show --worktree path:"<경로>" --json` 으로 workspace 가 만들어졌는지 보고, 있으면 `agent launch` 로 띄운다
- 에이전트 주소는 `outcome.sessionId`(Orca session ID)다. 예측하지 않고 응답에서 읽는다
- 응답이 사라지면 오류가 준 `operationId` 로 같은 명령에 `--retry-launch <operationId>` 를 붙여 다시 실행한다. 새 실행으로 다시 띄우지 않는다 — 에이전트가 둘 생기거나 지시가 두 번 들어간다

### 이 환경에서 넘기지 못하는 것

Orca CLI 1.4.311 의 `agent launch --help` 에는 에이전트에 환경변수나 명령 인자를 넘기는 옵션이 없다. 그래서 아래 둘은 적용하지 않고 9단계에서 그 사실을 보고한다.

- claude 의 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`(SKILL 의 「claude 로 띄울 때」). Code Mode 없이 뜬다
- codex 의 `--yolo`(SKILL 의 「codex 로 띄울 때」). 권한은 Orca 의 codex 실행 방식을 따른다

## 첫 지시

Orca CLI 1.4.311 의 도움말에는 **초안 옵션이 없다.** `--prompt` 로 넘긴 글은 바로 제출된다.

- 기본(초안)일 때는 `--prompt` 를 주지 않는다. 이슈 주소는 `--reference` 로 workspace 에 붙인다. 사용자가 채팅을 열고 직접 첫 메시지를 쓴다
- `--prompt` 일 때는 SKILL 의 「첫 지시」 골격대로 지은 지시를 `--prompt` 로 넘긴다. 채팅은 긴 지시도 접지 않는다
- 들어갔는지는 `orca agent read <sessionId> --json` 으로 확인한다. `state` 가 `working` 이면 지시가 실행 중이다. `state` 가 없으면 「모른다」이고, 끝났다는 뜻이 아니다

## 포커스

`worktree create --agent` 와 `agent launch` 는 기본으로 포커스를 옮기지 않는다. `옮겨줘` 면 한 명령일 때 `--activate`, 나눠 만들 때 `agent launch --focus` 를 붙인다. 옮기지 않았으면 따로 확인할 것이 없다.
