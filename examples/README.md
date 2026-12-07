# examples

핸드북을 레포에 들일 때 쓰는 예시입니다. 실제로 쓰는 개인 레포의 설정에서 프로젝트 정보를 빼고 일반화했습니다. 폴더 구조 그대로 레포 루트에 복사해 쓸 수 있습니다.

| 파일 | 내용 |
|---|---|
| [ADOPT.md](ADOPT.md) | 레포에 들이는 절차와 리허설 |
| [AGENTS.md](AGENTS.md) | 핸드북을 들인 뒤의 `AGENTS.md` 틀. `예)`는 지우고 레포 것으로 채웁니다 |
| [.claude/settings.json](.claude/settings.json) | Claude Code 권한 설정. 핸드북 2장의 금지를 도구가 막게 합니다 |
| [.githooks/](.githooks/) | `commit-msg`·`pre-commit`·`pre-push` hook |
| [tools/hooks/](tools/hooks/) | hook이 부르는 검사 스크립트 (Node.js, 의존성 없음) |

## 쓰는 법
1. `.claude/`, `.githooks/`, `tools/hooks/`를 레포 루트에 복사합니다.
2. `git config core.hooksPath .githooks`로 hook을 켭니다. 클론마다 한 번 합니다.
3. `pre-push`의 확인 명령(`npm run check`)을 레포 것으로 바꾸거나 지웁니다. 커밋 머리말 목록은 `check-commit-msg.mjs`에서 고칩니다.
4. 실패 예시로 정말 걸리는지 확인합니다 (핸드북 5-3). 예: 머리말 없는 커밋, `main`으로의 push.

## 알아 둘 것
- 권한 설정의 `Bash(...)`·`PowerShell(...)` 패턴은 명령 문자열을 맞춰 보는 것이라 빈틈이 있습니다. 그래서 hook과 겹쳐서 막습니다.
- 권한 설정은 새 세션부터 적용됩니다.
- hook은 `--no-verify`로 건너뛸 수 있습니다. 이건 권한 설정이 막습니다.

## 라이선스
이 폴더(`examples/`)는 [MIT](LICENSE)입니다. 저작권 고지만 남기면 레포에 그대로 넣어 쓸 수 있습니다. 핸드북 본문은 CC BY 4.0입니다.
