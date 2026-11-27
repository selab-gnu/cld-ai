# 예제 실행 및 확인 — 계산기 CI/CD 사용 가이드

> 이 문서는 GUIDE 로 **완성한 CI/CD 를 돌려 보고, 성공·실패·차단·분석·배포가 기대대로 동작하는지 확인하는 방법**을 안내한다.
> 만드는 과정은 [GUIDE.md](GUIDE.md) 를 따른다.

**시작 조건**: [GUIDE.md](GUIDE.md) 6단계까지 마친 상태
- 공개 저장소 `my-calculator-ci` 에 `.github/workflows/ci.yml` 이 있다.
- Ruleset `main 보호` 가 Active 이고, 필수 검사로 `build-test` 가 걸려 있다.
- 내 컴퓨터의 `~/git/my-calculator-ci` 가 `main` 이고 최신이다 (`git switch main && git pull`).

| 표시 | 하는 곳 |
| --- | --- |
| 🖥️ **터미널** | `~/git/my-calculator-ci` 안 |
| 🌐 **GitHub** | `https://github.com/<내 아이디>/my-calculator-ci` |

시나리오 번호: **G**(성공) · **M**(수동 실행) · **F**(테스트 실패) · **K**(컴파일 오류) · **Q**(SonarQube) · **D**(배포)

---

## 1단계: 저장소와 워크플로 확인

🖥️

```bash
ls -a
ls .github/workflows
git log --oneline | head
```

✅ **확인**

```
.  ..  .git  .github  .gitignore  CMakeLists.txt  README.md  main.cpp  sonar-project.properties  sum.cpp  sum.h  sum_test.cpp
ci.yml
```

- [ ] 🌐 최근 커밋 옆에 ✅ 가 있고, 클릭하면 `CI / build-test` 가 보인다.
- [ ] 🌐 **Settings › Rules › Rulesets** 에 `main 보호` 가 Active 다.

---

## 2단계: 성공한 실행 읽기 · 손으로 실행하기

| # | 이렇게 해 본다 | 이렇게 되어야 한다 |
| --- | --- | --- |
| G1 | 🌐 Actions → 맨 위 ✅ 실행 → Summary | 이벤트, 커밋, 잡 `build-test` ✅, `테스트 N개, 실패 0개` |
| G2 | Artifacts 의 `test-results` 내려받기 | `test-results.xml` 안에 `<testcase name="SUM_TEST_1" …>` |
| G3 | `build-test` → `도구 버전 확인` 스텝 | `cmake version 3.…`, `g++ (Ubuntu …)` |
| G4 | `Configure` 스텝 | googletest 내려받기 후 `-- Build files have been written to: …/build` |
| G5 | `Test` 스텝 | `[  PASSED  ] N tests.` |
| M1 | 🌐 Actions → **CI** → **Run workflow** → `main` | 이벤트가 `workflow_dispatch` 인 새 실행 ✅ |
| M2 | 끝난 실행 → **Re-run jobs** → **Re-run all jobs** | `Attempt #2` 표시 |

🖥️ 터미널에서:

```bash
gh run list --limit 5
gh run view
gh run download --name test-results --dir /tmp/calc-result && ls /tmp/calc-result
```

---

## 3단계: 테스트 실패 — PR 이 막히는지 보기 ([실습 1]·[실습 2])

🖥️

```bash
git switch -c break/sum
sed -i '' 's/return (a + b);/return (a - b);/' sum.cpp        # Linux/Git Bash: sed -i 's/…/…/' sum.cpp
cmake --build build && ./build/testRunner                     # 내 컴퓨터에서도 실패
git commit -am "feat: change sum"
git push -u origin HEAD
gh pr create --fill
gh pr checks --watch
```

| # | 이렇게 해 본다 | 이렇게 되어야 한다 |
| --- | --- | --- |
| F1 | `gh pr checks` 결과 | `build-test` ❌ `fail` |
| F2 | 🌐 PR 화면 아래쪽 | `Some checks were not successful`, **Merge** 버튼 비활성 |
| F3 | 실패한 체크 → **Details** → `Test` 스텝 | `sum_test.cpp:6: Failure` … `Which is: 0`, `[  FAILED  ]` |
| F4 | `결과 요약`·`테스트 결과 파일 올리기` 스텝 | 실행됨 ✅ (`if: always()`), Summary 에 `실패 1개` 이상 |
| F5 | 🖥️ `gh run view --log-failed` | 실패한 스텝 로그만 출력 |

**고치기**

```bash
sed -i '' 's/return (a - b);/return (a + b);/' sum.cpp
git commit -am "fix: restore sum" && git push
gh pr checks --watch
```

| # | 이렇게 해 본다 | 이렇게 되어야 한다 |
| --- | --- | --- |
| F6 | 🌐 PR 화면 | 새 커밋 기준 ✅, **Merge** 활성 |
| F7 | 실습용이므로 닫기: 🖥️ `gh pr close --delete-branch` → `git switch main` | PR Closed |

---

## 4단계: 컴파일 오류는 Build 스텝에서 잡히는지 보기

🖥️

```bash
git switch -c break/compile
echo 'int broken( {' >> sum.cpp
git commit -am "chore: compile error test"
git push -u origin HEAD
gh pr create --fill
gh pr checks --watch
```

| # | 이렇게 해 본다 | 이렇게 되어야 한다 |
| --- | --- | --- |
| K1 | 실패한 잡의 스텝 목록 | `Build` ❌, `Test` 는 **건너뜀(회색)** |
| K2 | `Build` 로그 | `sum.cpp:…: error: …` (GCC 컴파일 오류) |
| K3 | Summary | `테스트 0개` — 테스트가 실행되지 않았다는 뜻 |
| K4 | 정리: 🖥️ `gh pr close --delete-branch` → `git switch main` | PR 닫힘 |

---

## 5단계: SonarQube Cloud 분석 확인 ([실습 3])

**시작 조건**: GUIDE 7단계 완료 (`SONAR_TOKEN`, `sonar-project.properties`, `sonar.yml`)

🖥️ 코드 스멜을 넣은 PR 을 만든다.

```bash
git switch -c try/sonar-smell
cat >> sum.cpp <<'EOF'

int unusedHelper(int x) {
  int unused = 0;
  return x;
}
EOF
git commit -am "chore: add code smell" && git push -u origin HEAD
gh pr create --fill
gh pr checks --watch
```

| # | 이렇게 해 본다 | 이렇게 되어야 한다 |
| --- | --- | --- |
| Q1 | PR 체크 목록 | `CI / build-test` ✅, `SonarQube / sonarqube` ✅ (분석 실행 자체는 성공) |
| Q2 | `SonarQube 분석` 스텝 로그 | `ANALYSIS SUCCESSFUL` 와 sonarcloud.io 결과 주소 |
| Q3 | 🌐 PR 화면의 SonarQube Cloud 결과(코멘트 또는 체크) / sonarcloud.io 의 Pull Requests | 새 이슈(사용하지 않는 변수 등)와 Quality Gate 결과 |
| Q4 | 정리: 🖥️ `gh pr close --delete-branch` → `git switch main` | PR 닫힘 |

> 💡 Quality Gate 를 PR 필수 조건으로 쓰려면 Rulesets 의 필수 검사에 SonarQube Cloud 검사를 추가한다 (선택).

---

## 6단계: 배포 확인 ([실습 4])

**시작 조건**: GUIDE 8단계 완료 (Secrets 4개, `deploy.yml`, target 을 내 디렉토리로 변경)

🖥️ `main.cpp` 의 출력을 바꾼 PR 을 올리고 합친다.

```bash
git switch -c feat/message
sed -i '' 's/"2 + 3 = "/"[v2] 2 + 3 = "/' main.cpp
cmake --build build && ./build/mainApp          # [v2] 2 + 3 = 5
git commit -am "feat: change message" && git push -u origin HEAD
gh pr create --fill
gh pr checks --watch
```

| # | 이렇게 해 본다 | 이렇게 되어야 한다 |
| --- | --- | --- |
| D1 | PR 체크 목록 | `build-test`, `sonarqube` 만 있고 **Deploy 는 없음** |
| D2 | 🖥️ `gh pr merge --merge --delete-branch` → `gh run list --limit 3` | main 에 대해 CI, SonarQube, **Deploy** 실행 |
| D3 | 🌐 Deploy 실행 → `서버로 복사` 스텝 | `Successfully executed transfer data to all host` 류의 성공 메시지. `host`·`password` 는 `***` 로 가려짐 |
| D4 | 🖥️ `ssh -p <포트> <계정>@<서버>` → `~/…/<내 아이디>-deploy/mainApp` | `[v2] 2 + 3 = 5` |

**테스트가 깨지면 배포되지 않는지** — 수동 실행으로 확인한다.

```bash
git switch -c try/deploy-guard
sed -i '' 's/return (a + b);/return (a - b);/' sum.cpp
git commit -am "chore: break" && git push -u origin HEAD
gh workflow run deploy.yml --ref try/deploy-guard
gh run watch
```

| # | 이렇게 해 본다 | 이렇게 되어야 한다 |
| --- | --- | --- |
| D5 | Deploy 실행 화면 | `테스트 (통과해야 배포)` ❌, `서버로 복사` **건너뜀** |
| D6 | 서버의 mainApp 실행 | 이전 버전 `[v2] 2 + 3 = 5` 그대로 |
| D7 | 정리: `git switch main` → `git push origin --delete try/deploy-guard` → `git branch -D try/deploy-guard` | 브랜치 삭제 |

---

## 문제 해결

[GUIDE.md 부록 B](GUIDE.md#부록-b-자주-겪는-문제) 를 본다. 자주 나오는 것:

| 증상 | 해결 |
| --- | --- |
| `sed: 1: "sum.cpp": …` | Linux 문법을 macOS 에서 썼다. macOS 는 `sed -i ''` |
| PR 체크가 `Waiting for status` 에 멈춤 | Rulesets 필수 검사 이름을 `build-test` 로 |
| Deploy `i/o timeout` | 서버가 외부에서 접속되지 않는다 → GUIDE 8-3 self-hosted runner |
| 실습용 브랜치·PR 이 많다 | `gh pr list --state open` → `gh pr close <번호> --delete-branch` |
