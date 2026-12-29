# 모듈 — superpowers — 하니스 엔지니어링

> 상태: 초안 · 담당: 이선아 교수

## 목적

Jesse Vincent(obra)가 만든 **superpowers** 플러그인을 Claude Code에 설치하고, 할 일 관리 앱에 **반복 할 일** 기능을 추가하는 실습으로 **설계 대화 → 설계 문서 → 구현 계획 → 서브에이전트 구현(TDD + 리뷰) → 마무리**로 이어지는 개발 방법론을 익히며, 스킬이 스스로 발동해 에이전트의 작업 습관을 바꾸는 하네스를 이해해 본다.

## superpowers란

**superpowers**는 코딩 에이전트를 위한 **소프트웨어 개발 방법론**입니다. 서로 조합되는 **스킬 15개**와, 에이전트가 그 스킬을 반드시 쓰게 만드는 지시로 이루어져 있습니다. Jesse Vincent와 Prime Radiant가 만들었고, 무료 오픈소스(MIT 라이선스)입니다. Claude Code뿐 아니라 Codex, Cursor, Gemini CLI, GitHub Copilot CLI, OpenCode 등 여러 에이전트에 같은 스킬을 설치할 수 있습니다.

superpowers를 설치하면 에이전트는 "무엇을 만들까요?"라는 말에 **바로 코드를 쓰지 않습니다.** 먼저 무엇을 원하는지 묻고, 설계를 함께 다듬어 문서로 남기고, 작은 작업으로 나눈 계획을 쓴 뒤, 작업마다 **테스트를 먼저 쓰고** 리뷰를 거쳐 구현합니다. 계획이 승인되면 계획에서 벗어나지 않고 한두 시간씩 혼자 일하는 경우도 많다고 합니다.

### 핵심 개념 6가지

#### 1. 스킬은 저절로 발동한다
superpowers에는 외워야 할 전용 명령이 없습니다. 세션이 시작될 때 훅(SessionStart)이 **`using-superpowers`** 스킬을 넣어 주는데, 이 스킬은 "관련 스킬이 있을 가능성이 1%라도 있으면 **무엇이든 하기 전에** 그 스킬부터 불러라"라고 지시합니다. 그래서 "기능을 추가하고 싶어"라고 말하면 `brainstorming`이, "이 버그 고쳐줘"라고 말하면 `systematic-debugging`이 먼저 켜집니다. 사람은 **평소처럼 말하면** 됩니다.

#### 2. 설계가 승인되기 전에는 아무것도 만들지 않는다 — `brainstorming`
새 기능 요청을 받으면 에이전트는 먼저 코드를 읽고, 내 요청을 자기 말로 다시 정리하고, **만들 것이 달라지는 질문만 한 번에 하나씩** 합니다. 이해가 끝나면 **구현 방법 2~3가지를 장단점과 함께** 보여 주고 하나를 고르게 합니다. 그다음 설계 문서(`docs/superpowers/specs/날짜-주제-design.md`)를 써서 승인을 받습니다. 스킬 안에 **"설계 승인 전에는 코드·프로젝트 생성·의존성 설치 금지"** 라는 관문(HARD-GATE)이 있습니다.

#### 3. 작은 작업으로 쪼갠 계획 — `writing-plans`
승인된 설계는 **"이 코드베이스를 처음 보는 엔지니어도 따라 할 수 있는"** 구현 계획(`docs/superpowers/plans/날짜-기능.md`)이 됩니다. 계획은 작은 작업(task)의 목록이고, 각 작업에는 **고칠 파일 경로, 먼저 쓸 실패 테스트, 확인 명령, 커밋**이 체크박스로 적힙니다.

#### 4. 작업마다 새 서브에이전트와 리뷰 — `subagent-driven-development`
계획을 실행할 때 작업 하나마다 **새 서브에이전트**가 구현하고, 또 다른 **리뷰어 서브에이전트**가 "계획(스펙)대로인가 + 코드 품질은 어떤가"를 확인한 뒤 다음 작업으로 넘어갑니다. 모든 작업이 끝나면 **브랜치 전체를 한 번 더 리뷰**합니다. 중간에 "계속할까요?"라고 묻지 않고 끝까지 진행하며, 애매한 결정은 스스로 판단해 **진행 기록(ledger)** 에 이유와 함께 남깁니다. 더 저렴한 방식으로 **Native**(`executing-plans`: 현재 세션이 직접 구현하고 마지막에 한 번 리뷰)도 고를 수 있습니다.

#### 5. 테스트 먼저, 예외 없이 — `test-driven-development`
**"실패하는 테스트 없이 제품 코드를 쓰지 않는다"** 가 철칙(Iron Law)입니다. 실패 테스트 작성 → 실패하는 것을 직접 확인(RED) → 통과할 만큼만 구현(GREEN) → 정리(REFACTOR) → 커밋. 테스트보다 먼저 쓴 코드는 "참고용으로 남기지도 말고" **지우고 다시** 씁니다.

#### 6. 증거 없이 "완료"라고 말하지 않는다 — `verification-before-completion`
"다 됐습니다", "테스트 통과합니다"라고 말하기 전에 **그 말을 증명하는 명령을 지금 실행하고 출력을 읽어야** 합니다. 버그는 `systematic-debugging`의 4단계(원인 조사 → 패턴 분석 → 가설 검증 → 구현)로 **원인을 찾은 뒤에만** 고칩니다.

### 기본 워크플로

```
"○○ 기능을 추가하고 싶어"
   │
   ▼
brainstorming                  질문 → 구현 방법 2~3개 중 선택 → 설계 문서 승인
   │                           docs/superpowers/specs/YYYY-MM-DD-<주제>-design.md
   ▼
writing-plans                  작은 작업 목록 (파일·실패 테스트·확인 명령·커밋)
   │                           docs/superpowers/plans/YYYY-MM-DD-<기능>.md
   ▼
using-git-worktrees            격리된 작업 공간(워크트리) 또는 새 브랜치
   │
   ▼
subagent-driven-development    작업마다: 구현 서브에이전트(TDD) → 리뷰 서브에이전트
 (또는 executing-plans)         끝나면: 브랜치 전체 리뷰
   │
   ▼
finishing-a-development-branch 테스트 확인 → ① 로컬 병합 ② PR ③ 그대로 두기
```

### 스킬 15개

| 분류 | 스킬 | 하는 일 |
|---|---|---|
| 시작 | `using-superpowers` | 세션 시작 때 자동으로 실린다. "스킬부터 확인하라"는 규칙 |
| 설계·계획 | `brainstorming` | 만들기 전에 의도를 끌어내고 설계 문서를 승인받는다 |
| | `writing-plans` | 설계를 작은 작업 단위의 구현 계획으로 만든다 |
| 실행 | `subagent-driven-development` | 작업마다 새 서브에이전트 구현 + 리뷰 (가장 꼼꼼) |
| | `executing-plans` | 현재 세션이 직접 구현하고 마지막에 한 번 리뷰 (가장 저렴) |
| | `dispatching-parallel-agents` | 서로 독립된 일을 서브에이전트 여러 개로 동시에 |
| | `using-git-worktrees` | 브랜치별로 분리된 작업 폴더를 만든다 |
| | `finishing-a-development-branch` | 병합·PR·보류를 고르고 작업 공간을 정리한다 |
| 테스트·디버깅 | `test-driven-development` | RED → GREEN → REFACTOR |
| | `systematic-debugging` | 4단계로 근본 원인을 찾은 뒤에 고친다 |
| | `verification-before-completion` | 완료를 말하기 전에 증거 명령을 실행한다 |
| 리뷰 | `requesting-code-review` | 리뷰어 서브에이전트에게 변경 검토를 맡긴다 |
| | `receiving-code-review` | 받은 리뷰를 맹목적으로 따르지 않고 검증한 뒤 반영한다 |
| 메타 | `writing-skills` | 나만의 새 스킬을 만든다 (스킬도 TDD로) |
| | `diagnosing-superpowers` | 세션에서 superpowers가 왜 이상하게 동작했는지 조사한다 |

### 추가로 알아두면 좋은 개념

| 개념 | 설명 |
|---|---|
| **`superpowers:` 접두어** | Claude Code에서 플러그인 스킬의 정식 이름은 `superpowers:brainstorming`처럼 플러그인 이름이 앞에 붙습니다. 저절로 발동하므로 직접 부를 일은 거의 없지만, 꼭 쓰게 하고 싶으면 `/superpowers:brainstorming`처럼 입력할 수 있습니다. |
| **워크트리(worktree)** | 같은 저장소를 다른 폴더에 하나 더 펼쳐 놓고 다른 브랜치로 작업하는 git 기능입니다. 원래 작업 폴더를 건드리지 않고 기능을 만들 수 있습니다. superpowers는 만들기 전에 **동의를 묻습니다.** |
| **main에서 바로 작업하지 않기** | 계획을 실행할 때 현재 브랜치가 `main`이면 먼저 새 브랜치를 만듭니다. 병합은 마지막에 사람이 고릅니다. |
| **진행 기록(ledger)** | 서브에이전트 실행 중의 진행 상황과 판단 근거를 `.superpowers/sdd/<계획 이름>/progress.md`에 남깁니다. git이 무시하는 임시 폴더라 커밋되지 않습니다. 대화가 길어져 맥락이 줄어도 여기서 이어 갑니다. |
| **작은 변경의 지름길** | 고칠 내용 전체를 한 메시지에 보여 줄 수 있을 만큼 작은 변경이면, 설계 문서와 계획 없이 **변경 내용을 보여 주고 승인받은 뒤** 바로 고칩니다 (v7.1.0). |
| **Visual Companion** | `brainstorming` 중 화면 모양을 정해야 할 때 브라우저 탭에 시안을 띄워 보여 주는 선택 기능입니다. 이 실습(CLI 앱)에서는 거의 쓰이지 않습니다. |
| **질문 건너뛰기** | "질문 말고 그냥 만들어"라고 하면 `brainstorming`이 끝나고 바로 진행합니다. 다만 이번 실습에서는 과정을 보기 위해 질문에 답합니다. |
| **비용** | 서브에이전트 방식은 작업마다, 리뷰마다 새 맥락을 쓰므로 **토큰을 많이 씁니다.** 사용량이 걱정되면 실행 방식으로 Native를 고르세요. |
| **텔레메트리** | Visual Companion 화면의 로고가 superpowers 버전 정보를 함께 불러옵니다. 끄려면 환경 변수 `SUPERPOWERS_DISABLE_TELEMETRY`를 켭니다. |

## 이 모듈에서 다루는 것

| 구분 | 내용 |
|---|---|
| 설치 | Claude Code에서 `/plugin install superpowers@claude-plugins-official` |
| 설계 | `brainstorming` — 평소 말투의 요청 → 질문에 답하기 → 구현 방법 선택 → 설계 문서 승인 |
| 계획 | `writing-plans` — 작업 목록 검토, 실행 방식(Subagent-driven / Native) 선택 |
| 구현 | `using-git-worktrees` + `subagent-driven-development` + `test-driven-development` — 작업마다 실패 테스트 → 구현 → 리뷰 |
| 디버깅 | `systematic-debugging` — 예제 앱에 원래 있던 버그(`done abc` → "NaN번 할 일…")를 원인부터 찾아 고치기 |
| 마무리 | `verification-before-completion` + `finishing-a-development-branch` — 증거 확인 후 `main`에 병합 |
| 실습 예제 | `todo-app` 할 일 관리 CLI에 "완료하면 다음 회차가 생기는 반복 할 일" 추가 |

## 같은 예제로 본 하네스 비교

M33(mattpocock/skills), M35(gstack), M37(pstack), M41(superpowers)은 모두 같은 `todo-app` + 반복 할 일 예제를 씁니다.

| 관점 | mattpocock/skills (M33) | gstack (M35) | pstack (M37) | superpowers (M41) |
|---|---|---|---|---|
| 철학 | 작고 조합 가능한 스킬. 과정은 사람이 쥠 | 스프린트 전체를 역할별 과정으로 제공 | "빨리 가려면 먼저 깊게" | **방법론을 강제하는 스킬**. 설계 → 계획 → TDD |
| 입구 | 단계마다 다른 스킬 | `/office-hours`부터 순서대로 | `/poteto-mode` 하나 | **명령 없음.** 평소처럼 말하면 스킬이 저절로 발동 |
| 사람의 결정 | 인터뷰로 하나씩 합의 | 단계마다 질문 | 프롬프트에 미리 담음 | 설계 대화에서 한 번에 하나씩 묻고, **설계와 계획을 승인** |
| 계획 | 스펙·티켓 문서 | 설계 문서 + `/autoplan` | 계획 스킬 없음 | **설계 문서 + 작업 단위 계획 문서** 두 개를 커밋 |
| 구현 | 사람이 진행 | 역할별 과정 | 서브에이전트 시안 경쟁 | **작업마다 새 서브에이전트 + 리뷰어** |
| 검증 | `tdd` + 두 축 리뷰 | `/review` + `/qa` | 검증 스킬 + `/interrogate` | **TDD 철칙 + 작업 리뷰 + 브랜치 리뷰 + 증거 확인** |
| 주 대상 도구 | 여러 에이전트 | Claude Code | Cursor | **여러 에이전트** (Claude Code, Codex, Cursor 등) |

## 문서 구성

- [GUIDE.md](GUIDE.md) — 이 실습에서 할 일과 0~7단계 따라하기 (단계별 규칙·산출물·체크리스트)
- [SAMPLE.md](SAMPLE.md) — 예제 앱 `todo-app`을 직접 실행해 보는 순서, 실습 후 바뀌는 점
- [todo-app/](todo-app/) — 실습 출발점이 되는 할 일 관리 CLI (Node.js, 의존성 없음, 테스트 5개). 강의 자료 저장소 밖으로 복사해서 사용

## 산출물 4종 (체크리스트)

- [x] 가이드 — GUIDE.md 단계 목적·입력·산출물·체크리스트
- [ ] 규칙 — CLAUDE.md 조각 (superpowers는 세션 시작 훅으로 `using-superpowers` 규칙을 주입하므로 별도 CLAUDE.md가 필요 없음. 사람의 CLAUDE.md 지시가 스킬보다 우선)
- [x] 자동화 — superpowers 스킬 15개 + SessionStart 훅, 실행 중 생기는 구현·리뷰 서브에이전트
- [x] 샘플 — SAMPLE.md 예제 앱 `todo-app` 실행 순서와 실습 후 변화

## 품질 기준

동작하는 샘플 또는 재현 가능한 프롬프트가 반드시 첨부되어야 하며, 문서는 따라 하면 되는 수준이어야 한다.

## 기준 버전과 주의 사항

- superpowers **v7.1.0** (obra/superpowers 2026-12-11 커밋 `522986d`), MIT 라이선스
- 가이드는 **Claude Code**에서 쓰는 방법으로 작성했습니다.
- 에이전트의 질문과 답변 문구는 매번 다릅니다. 가이드의 예시는 흐름을 보여 주기 위한 것이며, **질문의 뜻에 맞게** 답하면 됩니다.
- 서브에이전트 방식은 토큰 사용량이 큽니다. 사용량이 적은 요금제라면 4단계에서 실행 방식으로 Native를 고르세요.
- superpowers는 업데이트가 잦습니다. 버전이 바뀌면 질문 순서나 파일 위치가 조금 달라질 수 있습니다. 변경 내용은 저장소의 `RELEASE-NOTES.md`에서 확인합니다.

## 참고 링크
- superpowers 저장소: https://github.com/obra/superpowers
- 스킬 원문: https://github.com/obra/superpowers/tree/main/skills
- 변경 기록: https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md
- Claude 공식 플러그인 페이지: https://claude.com/plugins/superpowers
- superpowers 마켓플레이스(관련 플러그인 모음): https://github.com/obra/superpowers-marketplace
