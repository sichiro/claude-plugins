# Orca — `wt-done` 명령

`HERDR_ENV` 와 `HC_TERMINAL_ID` 가 없고 `ORCA_CLI_COMMAND` 가 있을 때 읽는다. worktree 하나가 Orca **workspace** 하나다.

실행 파일은 `ORCA_CLI_COMMAND` 의 값이다. 아래 `orca` 는 그 값으로 바꿔 쓴다. 명령 전체는 `orca skills get orca-cli` · `orca <명령> --help` 가 정본이다. 아래는 이 스킬이 쓰는 것만이다.

## 내 자리 찾기

`orca worktree current --json` 이 이 세션의 cwd 를 감싸는 workspace 를 준다. 그 경로가 지금 작업 중인 worktree 와 같은지 대조한다.

```
orca worktree current --json | TOP="$(git rev-parse --show-toplevel)" python3 -c '
import json, os, sys
w = json.load(sys.stdin)["result"]["worktree"]
print("ok" if w["path"] == os.environ["TOP"] else "mismatch", w["id"], w["path"])'
```

- 출력이 `ok` 로 시작하지 않으면(빈 값·`mismatch`·오류) 멈추고 묻는다. 출력의 workspace id(`<repo-id>::<경로>`)를 4단계에서 글자 그대로 쓴다
- 메인 체크아웃도 Orca workspace 다. `ok` 여도 그 경로가 메인 체크아웃이면 멈추고 묻는다 — 지울 worktree 가 아니다

같은 workspace 의 다른 에이전트와 터미널은 아래로 센다. 4단계가 이것들을 함께 멈춘다.

```
orca agent list --json | WT="<workspace id>" python3 -c '
import json, os, sys
me = os.environ.get("ORCA_AGENT_SESSION_ID", "")
for a in json.load(sys.stdin)["result"]["agents"]:
    if a["worktreeId"] == os.environ["WT"] and a["orcaSessionId"] != me:
        print(a["orcaSessionId"], a["kind"], a["agent"], a["state"], a.get("title", ""))'
orca terminal list --worktree id:"<workspace id>" --json
```

- `agent list` 는 다른 저장소의 에이전트까지 전부 준다. `worktreeId` 로 거르지 않고 세지 않는다
- 이 세션이 채팅이면 `ORCA_AGENT_SESSION_ID` 가 제 session ID 다. 그 행은 빼고 센다
- `agent list` 출력이 `truncated: true` 면 목록이 잘린 것이다. 센 값을 쓰지 않고 멈추고 묻는다
- `terminal list` 에는 개발 서버 같은 일반 터미널도 나온다. 0단계 보고에 함께 적는다

## 다른 에이전트 닫기

위에서 센 터미널 중 이 세션이 아닌 것만 닫는다.

```
orca terminal close --terminal <handle> --json
```

Orca CLI 1.4.311 의 `agent --help` 에는 채팅을 닫는 명령이 없다. 채팅은 닫지 않고 4단계에 맡긴다.

## worktree 제거

Orca 가 git worktree 제거와 workspace 정리를 한 명령으로 한다. 「내 자리 찾기」에서 `ok` 로 확인한 workspace id 를 글자 그대로 넣는다.

```
orca worktree rm --worktree id:"<workspace id>" --json
```

- `--worktree current`·`active` 는 Orca 가 거부한다. 확인한 id 를 넣는다
- `--force` 를 붙이지 않는다. 미커밋·untracked 를 이유로 거부하면 멈추고 묻는다 — 0단계에서 비어 있던 것이 생긴 것이다
- `--delete-branch` 를 붙이지 않는다. 로컬 브랜치는 Herdr 환경과 같이 남긴다
- 실행하면 Orca 가 `removing: true`·`stopsCaller: true` 로 답한 뒤 이 세션을 포함한 workspace 의 모든 세션을 멈추고 지운다. 그 뒤의 실패는 Orca 로그에만 남는다. **끝 보고는 이 명령 전에 마친다**
- `removing: true` 는 지워졌다는 확인이 아니다. 확인은 사용자가 Orca 사이드바에서 한다 — 이 세션은 이미 끝나 있다
