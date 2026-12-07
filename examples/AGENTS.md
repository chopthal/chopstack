# <레포 이름> 에이전트 작업 지침

> 먼저 [`docs/agent-handbook.md`](docs/agent-handbook.md)(에이전트 핸드북)를 읽는다. 공통 원칙은 핸드북이 정한다.
> 이 문서에는 이 레포에만 해당하는 것만 둔다. 핸드북과 다르면 더 엄격한 쪽을 따른다. 애매하면 멈추고 사용자에게 묻는다.
> 핸드북 사본은 고치지 않는다. 고칠 점은 보고만 한다.
> 이 문서는 <N>줄 이하로 유지한다 (핸드북 5-5).

## 1. 실행과 확인

| 목적 | 명령 |
|---|---|
| 확인 명령 ("됐다" 전에 반드시) | `npm run check` (lint → 타입 검사 → 단위 테스트, 통과면 0) |
| 실행 | `npm run dev` (포트 3000) |
| 기능 확인 | [`docs/features/`](docs/features/) 의 해당 기능 파일 |

## 2. 한 단계 올릴 일 (핸드북 3장)
- 예) 공용 모듈이나 여러 화면을 함께 건드리면 최소 보통 일이다.
- 예) DB 스키마 변경은 큰 일이다. 반영 명령은 사용자에게 안내만 한다.

## 3. 되돌리기 비싼 곳
- 예) main: 머지하면 배포된다.
- 예) 유료 API 호출 스크립트: 사용자가 시킬 때만 돌린다.

## 4. 주석 예외 (핸드북 4장)
- 예) 외부 API의 문서와 다른 실제 동작

## 5. 막는 장치

| 장치 | 무엇을 막나 | 왜 |
|---|---|---|
| `.claude/settings.json` (Claude Code 권한) | 확인 없이 PR 머지·`reset`, 강제 push·`--no-verify`·`stash`·`switch`/`checkout`·`reset --hard`·`core.hooksPath` 변경, `.env` 읽기·쓰기 | main 머지는 사용자 지시 때만 한다. 우회는 hook을 끈다. stash와 switch/checkout은 worktree 격리를 깬다. 새 세션부터 적용된다 |
| `.githooks/commit-msg` | 머리말 없는 커밋 메시지 | 기록 방식을 하나로 맞춘다 |
| `.githooks/pre-commit` | API 키·개인 키 모양의 추가 줄, `.env` 스테이징 | 커밋이 자율이라 비밀이 기록에 들어가는 길을 커밋 앞에서 막는다 |
| `.githooks/pre-push` | main으로의 직접 push, 확인 명령이 실패한 채 push | main 머지는 사용자 지시 때만 한다. push 전에 한 번은 깨끗해야 한다 |

hook은 클론마다 한 번 `git config core.hooksPath .githooks`로 켠다.

## 6. 문서 지도

| 상황 | 읽을 문서 |
|---|---|
| 모든 작업 | 이 문서, 핸드북 |
| 기능을 확인할 때 | `docs/features/README.md` |
| 용어가 헷갈릴 때 | `docs/glossary.md` |
| 반려나 사고가 났을 때 | `docs/rejections.md` |
