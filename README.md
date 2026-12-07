# chopstack

> 젓가락은 두 짝이 같이 움직여야 집힌다.

코딩 에이전트와 짝으로 일할 때 쓰는 공통 규칙, 「에이전트 핸드북」입니다. 각 레포에 사본을 두고, 에이전트가 일을 시작할 때 읽게 합니다.

- 본문: [HANDBOOK.md](HANDBOOK.md) (v0.14, 범용 1~6장)
- 예시: [examples/](examples/) (레포에 들이는 절차, `AGENTS.md` 틀, 권한 설정, git hook)
- 왜 만들었는지: [그래서 핸드북을 만들었다](https://reasoner.kr/posts/why-i-made-a-handbook/) (연재 3편)
  - 1편 [코드 대신 증거를 보기로 했다](https://reasoner.kr/posts/evidence-over-code/)
  - 2편 [남들은 같은 문제를 어떻게 풀었나](https://reasoner.kr/posts/how-others-solved-it/)

장비 제어 소프트웨어, 분석 코드, 웹서비스 레포에 들이며 다듬은 문서라, 되돌리기 비싼 환경에 맞춰져 있습니다. 필요한 부분만 가져가세요.

## 쓰는 법
1. `HANDBOOK.md`를 레포에 복사합니다 (예: `docs/agent-handbook.md`).
2. `AGENTS.md`나 `CLAUDE.md`에서 이 파일을 읽으라고 가리킵니다.
3. 구체 규칙과 막는 장치(권한 설정, hook, lint, 테스트)는 레포에 둡니다. [examples/](examples/)에서 시작할 수 있습니다.

## 라이선스
[CC BY 4.0](LICENSE). 출처(chopthal/chopstack)를 밝히면 자유롭게 복사·수정·재배포할 수 있습니다.
`examples/`의 설정과 스크립트는 [MIT](examples/LICENSE)입니다.

---

**English summary.** chopstack is a short handbook (in Korean) of shared rules for working with coding agents: change little that already works, prove "done" with evidence, turn repeated mistakes into hooks and lint instead of promises, and keep irreversible decisions (main merge, deploy) with a human. It grew out of equipment-control software, data-analysis code, and a web service. Licensed CC BY 4.0; `examples/` is MIT.
