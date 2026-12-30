# 개념

## CI/CD 와 GitHub Actions

**CI(지속적 통합)** 는 코드를 합칠 때마다 자동으로 빌드·테스트하는 것이고, **CD(지속적 배포)** 는 검사를 통과한 코드를 자동으로 배포하는 것이다. **GitHub Actions** 는 저장소의 `.github/workflows/` 폴더에 있는 YAML 파일만 읽어, GitHub 가 준비한 가상 컴퓨터(러너)에서 명령을 실행한다.

## 구성 요소

```yaml
name: CI                              # ① 워크플로 (workflow) — 파일 하나 = 자동화 하나
on: [push, pull_request]              # ② 이벤트 (event) — 언제 실행할까
jobs:
  build-test:                         # ③ 잡 (job) — 한 대의 러너에서 실행되는 일 묶음
    runs-on: ubuntu-latest            # ④ 러너 (runner) — 어떤 가상 컴퓨터에서
    steps:                            # ⑤ 스텝 (step) — 위에서 아래로 차례대로
      - uses: actions/checkout@v7     #    액션(action): 남이 만들어 둔 기능
      - run: cmake -S . -B build      #    run: 터미널 명령
```

| 용어 | 뜻 | 계산기 CI 에서 |
| --- | --- | --- |
| 워크플로 | `.github/workflows/*.yml` 파일 하나 | `ci.yml`(빌드·테스트), `sonar.yml`(정적 분석), `deploy.yml`(배포) |
| 이벤트 | 워크플로를 시작하는 사건 | `push`, `pull_request`, `workflow_dispatch` |
| 잡 | 같은 러너에서 실행되는 스텝 묶음 | `build-test`, `sonarqube`, `deploy` |
| 러너 | GitHub 가 빌려주는 깨끗한 가상 컴퓨터 | `ubuntu-latest` (CMake·GCC 설치되어 있음) |
| 스텝 | 잡 안의 작업 한 줄 | checkout → Configure → Build → Test |
| 시크릿 | 저장소에 숨겨 둔 비밀 값 | `SONAR_TOKEN`, `SSH_PASSWORD` |

> 💡 러너는 **매번 빈 컴퓨터**다. 그래서 항상 checkout 부터 시작하고, googletest 도 매번 새로 내려받아 빌드한다.

## 이 모듈에서 만드는 것

```
my-calculator-ci/                    ← 내 GitHub 공개 저장소
├── .github/workflows/
│   ├── ci.yml                       ← 3~4단계: push·PR 마다 빌드 + 테스트
│   ├── sonar.yml                    ← 7단계: SonarQube Cloud 정적 분석
│   └── deploy.yml                   ← 8단계: main 에 합쳐지면 SSH 배포
├── CMakeLists.txt  main.cpp  sum.h  sum.cpp  sum_test.cpp
├── sonar-project.properties  README.md(배지)  .gitignore
+ 저장소 설정: 브랜치 규칙(ruleset), Secrets
```

| 단계 | 내용 | 슬라이드 |
| --- | --- | --- |
| 1 | 준비 — 도구 확인, 계산기 복사, 로컬 빌드·테스트 | 0. 사전 준비 |
| 2 | GitHub 저장소 만들고 올리기 | 사전 준비 – 새 repo |
| 3 | 첫 CI 워크플로 | 1. 첫 워크플로 작성 |
| 4 | 실행 확인과 워크플로 다듬기 | 2. 실행 확인 |
| 5 | 테스트 실패와 수정, 상태 배지 | 3. 테스트 실패와 수정 · [실습 1] |
| 6 | PR 상태 체크와 브랜치 규칙 | 4~5 · [실습 2] |
| 7 | SonarQube Cloud 정적 분석 | 6 · [실습 3] |
| 8 | SSH 자동 배포 (CD) | 7 · [실습 4] |
| 9 | (도전) 알림 추가 | 8 · [실습 5] |

| 표시 | 하는 곳 |
| --- | --- |
| 🖥️ **터미널** | macOS 터미널 (Windows 는 Git Bash) |
| 📝 **편집기** | VS Code 등 |
| 🌐 **GitHub** | 브라우저의 github.com 저장소 화면 |

---

# 1 단계: 준비 — 도구 확인과 계산기 준비

**목적** — 필요한 도구를 확인하고, 계산기 예제를 새 폴더 `~/git/my-calculator-ci` 에 준비한 뒤 **내 컴퓨터에서 먼저 빌드·테스트가 통과**하는지 본다.

**입력** — 🖥️ 터미널

```bash
# 1) 도구 확인
git --version
cmake --version       # 3.16 이상
c++ --version         # macOS: xcode-select --install
gh auth status        # 로그인 안 되어 있으면 gh auth login

# 2) 계산기 복사 — 이 모듈의 calculator 폴더를 새 위치로
cp -R ~/git/cld-ai/01-github-action/M11-git-action-ci-calculator/calculator ~/git/my-calculator-ci
cd ~/git/my-calculator-ci
ls -a

# 3) 내 컴퓨터에서 먼저 빌드·테스트
cmake -S . -B build
cmake --build build
./build/mainApp
./build/testRunner
```

## 규칙

- **CI에 올리기 전에 내 컴퓨터에서 먼저 통과**시킨다.
- `cmake -S . -B build` 는 처음 한 번 googletest 를 인터넷에서 내려받는다. 회사·학교 망에서 막히면 다른 네트워크에서 시도한다.
- `build/` 폴더는 빌드 결과물이다. `.gitignore` 에 있어 커밋되지 않는다.
- Windows(MinGW) 에서는 `cmake -S . -B build -G "MinGW Makefiles"` 로 구성하고, 실행 파일은 `build\testRunner.exe` 다.

## 산출물

```
~/git/my-calculator-ci/
├── .gitignore                  build/, bw-output/, test-results.xml …
├── CMakeLists.txt  README.md  sonar-project.properties
├── main.cpp  sum.h  sum.cpp  sum_test.cpp
└── build/                      (커밋 안 됨) mainApp, testRunner
```

```
$ ./build/mainApp
2 + 3 = 5
$ ./build/testRunner
[==========] Running 1 test from 1 test suite.
[ RUN      ] SUM_TEST.SUM_TEST_1
[       OK ] SUM_TEST.SUM_TEST_1 (0 ms)
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 1 test.
```

## 체크리스트

- [ ] `~/git/my-calculator-ci` 에 위 파일들이 있다.
- [ ] `./build/mainApp` 이 `2 + 3 = 5` 를 출력한다.
- [ ] `./build/testRunner` 가 `[  PASSED  ] 1 test.` 다.

---

# 2 단계: GitHub 저장소 만들고 올리기

**목적** — 계산기를 git 저장소로 만들고, GitHub 에 **공개 저장소** `my-calculator-ci` 를 만들어 올린다.

**입력** — 🖥️ 터미널 (`~/git/my-calculator-ci` 안에서)

```bash
git init -b main
git add -A
git status                      # build/ 가 목록에 없어야 한다
git commit -m "feat: add calculator example"

gh repo create my-calculator-ci --public --source=. --remote=origin --push
gh repo view --web
```

<details>
<summary>gh 없이 웹에서 만드는 방법 (슬라이드 「사전 준비 – 새 repo 생성 / 파일 업로드」)</summary>

1. 🌐 https://github.com/new → Repository name `my-calculator-ci` → **Public** → README·.gitignore 추가 **체크하지 않음** → **Create repository**
2. 🖥️ 화면의 "…or push an existing repository from the command line" 명령 실행

```bash
git remote add origin https://github.com/<내 아이디>/my-calculator-ci.git
git push -u origin main
```

웹 화면의 **uploading an existing file** 로 파일을 올려도 되지만, `.gitignore` 같은 숨김 파일이 빠지기 쉬우므로 터미널을 권한다.
</details>

## 규칙

- 기본 브랜치 이름은 **`main`** 이다. 워크플로가 `main` 을 기준으로 동작한다.
- `CMakeLists.txt` 가 **저장소 최상위**에 있어야 한다. (`calculator/` 폴더째 올리면 워크플로 경로가 어긋난다)

## 산출물

- `https://github.com/<내 아이디>/my-calculator-ci` (파일 목록에 `CMakeLists.txt`, `sum.cpp` …)

## 체크리스트

- [ ] 🌐 저장소 첫 화면에 `CMakeLists.txt` 가 최상위에 보인다.
- [ ] 🌐 `build` 폴더가 올라가지 않았다.

---

# 3 단계: 첫 CI 워크플로

**목적** — 슬라이드 「1. 첫 워크플로 작성: ci.yml」 과 같은 최소 CI 를 만든다. **main 에 push 하거나 main 대상 PR 을 열 때마다** 빌드하고 테스트한다.

**입력** — 📝 새 파일 `.github/workflows/ci.yml`

```bash
mkdir -p .github/workflows
code .github/workflows/ci.yml
```

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Configure
        run: cmake -S . -B build
      - name: Build
        run: cmake --build build
      - name: Test
        run: ./build/testRunner
```

🖥️

```bash
git add .github/workflows/ci.yml
git commit -m "ci: add GitHub Actions workflow"
git push
gh run watch            # 진행 상황 따라가기
```

🌐 **Actions** 탭 → 왼쪽 **CI** → 맨 위 실행 → **build-test** → 스텝별 로그

## 규칙

- 위치는 정확히 **`.github/workflows/`** 다. 점과 s 를 빠뜨리면 무시된다.
- YAML 은 **스페이스 2칸** 들여쓰기. 탭 금지.
- 액션은 `@v7` 처럼 **버전을 붙인다**.
- 테스트 실행 파일이 0 이 아닌 종료 코드를 내면 그 스텝이 실패하고 워크플로가 ❌ 가 된다. googletest 는 실패한 테스트가 있으면 1 을 낸다.

## 산출물

- `.github/workflows/ci.yml` (최소 버전) · Actions 탭의 첫 실행 ✅

로그 예시 (`Test` 스텝):

```
▶ Run ./build/testRunner
[==========] Running 1 test from 1 test suite.
[ RUN      ] SUM_TEST.SUM_TEST_1
[       OK ] SUM_TEST.SUM_TEST_1 (0 ms)
[  PASSED  ] 1 test.
```

## 체크리스트

- [ ] Actions 탭에 **CI** 가 보이고 첫 실행이 ✅ 다.
- [ ] `Configure` 로그에 googletest 를 내려받는 줄이 있다.
- [ ] 🌐 저장소 첫 화면의 최근 커밋 옆에 ✅ 가 있다.

---

# 4 단계: 실행 확인과 워크플로 다듬기

**목적** — 슬라이드 「2. 워크플로 실행 확인」 을 해 보고, 실제 팀에서 쓰는 수준으로 다듬는다.

| 추가하는 것 | 왜 |
| --- | --- |
| `workflow_dispatch` | Actions 탭의 **Run workflow** 버튼으로 실행 |
| `permissions: contents: read` | 최소 권한 |
| `concurrency` | 같은 브랜치에 새 커밋이 오면 이전 실행 취소 |
| `timeout-minutes` | 무한 대기 방지 |
| `--gtest_output=xml:…` + 요약 + Artifact | 로그를 열지 않아도 테스트 개수·실패 수를 보고, 결과 파일을 남긴다 |

**입력** — 📝 `.github/workflows/ci.yml` 을 [workflows/ci.yml](workflows/ci.yml) 내용으로 **전체 교체**한다.

```bash
cp ~/git/cld-ai/01-github-action/M11-git-action-ci-calculator/workflows/ci.yml .github/workflows/ci.yml
git diff
git add -A && git commit -m "ci: add summary, artifact, permissions" && git push
```

🌐 **Actions** → 새 실행 → Summary 화면

```
build-test summary
### 테스트 1개, 실패 0개

Artifacts
  test-results   ⤓
```

## 규칙

- **잡 이름 `build-test` 는 바꾸지 않는다.** 6단계 필수 상태 검사 이름으로 쓰인다.
- `if: always()` 스텝은 앞 스텝이 실패해도 실행된다 (실패했을 때 결과가 더 필요하다).
- `test-results.xml` 은 커밋하지 않고 실행 기록에 첨부만 한다.
- 코드를 고치지 않고 다시 돌릴 때만 **Re-run jobs** 를 쓴다. 고쳤으면 새 커밋을 push 한다.

## 산출물

- `ci.yml` 최종본 (= [workflows/ci.yml](workflows/ci.yml))
- Summary 의 `테스트 1개, 실패 0개`, Artifact `test-results`

## 체크리스트

- [ ] 진행 중(노란 ●) → 성공(초록 ✅) 표시 변화를 보았다.
- [ ] Summary 에 테스트 개수가 보이고 Artifact 를 내려받을 수 있다.
- [ ] **Run workflow** 버튼으로 손으로 실행해 보았다.

---

# 5 단계: 테스트 실패와 수정 · [실습 1]

**목적** — 슬라이드 「3. 테스트 실패와 수정」 처럼 테스트를 일부러 깨뜨려 CI 가 잡아내는지 보고, 테스트 추가·배지 달기까지 한다. (아직 브랜치 규칙이 없으므로 main 에 바로 push 해도 된다)

**입력** — 📝 `sum_test.cpp` 의 기대값을 틀리게 바꾼다.

```cpp
EXPECT_EQ(3, sum(1, 1));   // 실패
```

```bash
cmake --build build && ./build/testRunner      # 내 컴퓨터에서도 실패 확인
git commit -am "test: break expected value" && git push
gh run watch
gh run view --log-failed                        # 실패한 스텝 로그만 보기
```

로그 예시:

```
[ RUN      ] SUM_TEST.SUM_TEST_1
/home/runner/work/my-calculator-ci/my-calculator-ci/sum_test.cpp:6: Failure
Expected equality of these values:
  3
  sum(1, 1)
    Which is: 2
[  FAILED  ] SUM_TEST.SUM_TEST_1 (0 ms)
 1 FAILED TEST
Error: Process completed with exit code 1.
```

**고치기** — 기대값을 `2` 로 되돌리고, 테스트를 하나 더 추가한다.

```cpp
TEST(SUM_TEST, SUM_TEST_2)
{
  EXPECT_EQ(0, sum(-1, 1));
}
```

```bash
cmake --build build && ./build/testRunner       # 2 tests PASSED
git commit -am "test: restore value and add negative case" && git push
```

**배지** — 🌐 Actions → **CI** → ⋯ → **Create status badge** → Branch `main` → 복사 → `README.md` 첫 줄 아래에 붙여 넣는다.

```markdown
[![CI](https://github.com/<내 아이디>/my-calculator-ci/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/<내 아이디>/my-calculator-ci/actions/workflows/ci.yml)
```

```bash
git commit -am "docs: add CI badge" && git push
```

## 규칙

- 실패 원인은 **로그의 `Failure` 줄(파일:줄 번호)과 `Expected` / `Which is`** 로 찾는다.
- 실패한 스텝 다음의 스텝(`Test` 이후)은 건너뛰지만, `if: always()` 인 요약·결과 파일 스텝은 실행된다.

## 산출물

- 테스트 2개 (`SUM_TEST_1`, `SUM_TEST_2`), README 배지

## 체크리스트 ([실습 1])

- [ ] ci.yml 을 추가하고 Actions 탭에서 성공을 확인했다.
- [ ] 테스트를 하나 더 추가했다.
- [ ] 테스트를 일부러 실패시키고 로그에서 실패한 테스트를 찾았다.
- [ ] README 에 **CI passing** 배지가 보인다.

---

# 6 단계: PR 상태 체크와 브랜치 규칙 · [실습 2]

**목적** — `main` 에 바로 push 하지 않고 **브랜치 → PR → 체크 통과 → 리뷰 → merge** 로 일한다. 체크가 실패한 PR 은 합칠 수 없게 한다.

## 6-1. 브랜치 규칙(Ruleset) 만들기

🌐 저장소 → **Settings** → **Rules › Rulesets** → **New ruleset** → **New branch ruleset**

| 항목 | 입력 |
| --- | --- |
| Ruleset Name | `main 보호` |
| Enforcement status | **Active** |
| Target branches | **Add target** → **Include default branch** |
| Branch rules | ✅ Restrict deletions · ✅ Block force pushes |
| | ✅ **Require a pull request before merging** — Required approvals: 혼자 실습 `0`, 짝 실습 `1` |
| | ✅ **Require status checks to pass** → **Add checks** → `build-test` |

**Create** 클릭.

> 💡 **Add checks** 목록에는 최근에 실행된 적이 있는 잡만 나온다. `build-test` 가 안 보이면 4단계 실행이 있는지 확인한다.
> 💡 슬라이드의 「Settings › Branches › Add branch protection rule」 화면도 같은 기능이다. 둘 중 하나만 쓴다.

## 6-2. 실패하는 PR 이 막히는지 보기

```bash
git switch -c feature/<내 이름>-break
# 📝 새 테스트 파일 대신 sum_test.cpp 에 실패하는 테스트 추가
cat >> sum_test.cpp <<'EOF'

TEST(SUM_TEST, SUM_TEST_BREAK)
{
  EXPECT_EQ(5, sum(2, 2));
}
EOF
git commit -am "test: failing case for PR check"
git push -u origin HEAD
gh pr create --fill
gh pr checks --watch
```

🌐 PR 화면 아래쪽 — `CI / build-test (pull_request)` ❌, **Merge** 버튼 비활성

**고치기** — 같은 브랜치에서 기대값을 `4` 로 고쳐 push → 체크가 자동으로 다시 실행되어 ✅

```bash
sed -i '' 's/EXPECT_EQ(5, sum(2, 2));/EXPECT_EQ(4, sum(2, 2));/' sum_test.cpp   # Linux/Git Bash: sed -i 's/…/…/'
git commit -am "test: fix expected value" && git push
gh pr checks --watch
gh pr merge --merge --delete-branch     # (리뷰 필수면 리뷰 승인 후)
git switch main && git pull
```

## 규칙

- 이제 `main` 에 직접 push 하면 `GH013: Repository rule violations found` 로 거부된다.
- 실패한 PR 은 **같은 브랜치에 커밋을 추가 push** 해서 고친다.
- 여러 명이 한 저장소로 실습할 때는 같은 파일을 동시에 고치면 충돌한다. 각자 새 소스·테스트 파일을 만들어 수정한다.

## 산출물

- Ruleset `main 보호`, 합쳐진 PR

## 체크리스트 ([실습 2])

- [ ] main 에 보호 규칙(PR 필수, build-test 필수)을 설정했다.
- [ ] 테스트가 실패하는 PR 의 merge 가 막혔다.
- [ ] 고쳐서 push 하자 체크가 다시 실행되어 통과했다.
- [ ] (짝 실습) 다른 수강생의 리뷰 승인 후 merge 했다.

---

# 7 단계: SonarQube Cloud 정적 분석 · [실습 3]

**목적** — PR 마다 C/C++ 코드 품질을 자동 분석한다. 러너는 내 PC 의 `localhost:9000` 에 접속할 수 없으므로 **SonarQube Cloud** 를 쓴다.

## 7-1. SonarQube Cloud 준비 (🌐)

1. https://sonarcloud.io → **GitHub 계정으로 로그인**
2. 내 GitHub 계정(조직) import → `my-calculator-ci` 를 선택해 프로젝트 생성
3. 프로젝트 정보에서 **Organization key**, **Project key** 확인
   1. 프로젝트 화면 왼쪽 위의 **메뉴 아이콘(☰)** 을 눌러 왼쪽 메뉴를 연다. (화면이 바뀌어 메뉴가 기본으로 접혀 있다)
   2. 메뉴의 **프로젝트(Project)** 항목 아래에 있는 **프로젝트 정보(Project Information)** 를 선택한다.
   3. 열린 화면에서 **Project Key** 와 **Organization Key** 를 각각 복사해 둔다. (7-2 에서 `sonar-project.properties` 에 넣는다)

   | 키 | 값 모양 (예) |
   | --- | --- |
   | Organization Key | GitHub 아이디(소문자) — `saleese` |
   | Project Key | `조직키_저장소이름` — `saleese_my-calculator-ci` |

   > ⚠️ 예와 비슷해 보여도 짐작해서 쓰지 말고 **화면 값을 그대로 복사**한다. 하나라도 틀리면 분석 단계에서 `Project not found` 오류가 난다.
   >
   > 💡 메뉴 이름은 화면 언어 설정에 따라 영어(Project Information)나 한국어(프로젝트 정보)로 보인다. 화면 구성은 앞으로도 바뀔 수 있으니, 메뉴가 안 보이면 왼쪽 위 메뉴 아이콘부터 찾는다.
4. **Administration › Analysis Method** 에서 **Automatic Analysis 끄기** (C/C++ 는 CI 기반 분석을 쓴다)
5. **My Account › Security** 에서 토큰 생성 → 복사
6. GitHub 저장소 **Settings › Secrets and variables › Actions › New repository secret** → Name `SONAR_TOKEN`, Secret 에 토큰 붙여 넣기

## 7-2. 설정 파일과 워크플로 추가

📝 `sonar-project.properties` 의 두 값을 7-1 의 3번(프로젝트 정보)에서 복사한 값으로 바꾼다.

```properties
sonar.organization=<organization key>
sonar.projectKey=<project key>
```

```bash
git switch -c ci/sonar
cp ~/git/cld-ai/01-github-action/M11-git-action-ci-calculator/workflows/sonar.yml .github/workflows/
git add -A && git commit -m "ci: add SonarQube Cloud analysis"
git push -u origin HEAD
gh pr create --fill
gh pr checks --watch
```

🌐 PR 화면에 `SonarQube / sonarqube (pull_request)` 체크와 SonarQube Cloud 의 Quality Gate 결과가 표시된다. 합친 뒤 🌐 sonarcloud.io 프로젝트 화면에서 main 분석 결과를 본다.

## 규칙

- 토큰은 **secret 으로만** 전달한다. `sonar-project.properties` 나 워크플로에 직접 쓰지 않는다.
- **Build Wrapper** 가 빌드 중 컴파일 정보(`compile_commands.json`)를 모아 C/C++ 분석에 쓴다. 빌드 명령은 꼭 `build-wrapper-linux-x86-64 --out-dir … cmake --build build` 처럼 감싸서 실행한다.
- `fetch-depth: 0` 으로 전체 이력을 받아야 새 코드 판별이 정확하다.
- `build/**` (googletest 소스 포함)는 분석에서 제외한다.

## 체크리스트 ([실습 3])

- [ ] SonarQube Cloud 프로젝트를 만들고 `SONAR_TOKEN` 을 등록했다.
- [ ] `sonar.yml` 실행이 ✅ 이고 sonarcloud.io 에 분석 결과가 있다.
- [ ] PR 화면에서 Quality Gate 결과를 확인했다.
- [ ] 사용하지 않는 변수 등 코드 스멜을 넣어 새 이슈가 검출되는지 확인했다.

---

# 8 단계: SSH 자동 배포 (CD) · [실습 4]

**목적** — PR 이 `main` 에 합쳐질 때만 `mainApp` 을 실습 서버로 복사한다. (Jenkins 실습 Exercise #5 「merge 시에만 배포」를 구조적으로 해결)

## 8-1. Secrets 등록 (🌐 Settings › Secrets and variables › Actions)

| Name | 값 |
| --- | --- |
| `SSH_HOST` | 실습 서버 IP (교수자 안내) |
| `SSH_PORT` | SSH 포트 |
| `SSH_USER` | 서버 계정 |
| `SSH_PASSWORD` | 서버 비밀번호 (키를 쓰면 `SSH_KEY` 에 개인 키) |

## 8-2. 배포 워크플로 추가

📝 [workflows/deploy.yml](workflows/deploy.yml) 을 복사하고 `target` 을 **나만의 디렉토리**로 바꾼다.

```bash
git switch -c ci/deploy
cp ~/git/cld-ai/01-github-action/M11-git-action-ci-calculator/workflows/deploy.yml .github/workflows/
# 📝 target: /home/guest/exampleDeploy → /home/guest/<내 아이디>-deploy
git add -A && git commit -m "ci: deploy mainApp over SSH"
git push -u origin HEAD
gh pr create --fill
gh pr checks --watch          # PR 에서는 CI·SonarQube 만 돈다. Deploy 는 안 돈다
gh pr merge --merge --delete-branch
git switch main && git pull
gh run watch                  # main 에서 Deploy 를 고른다
```

🖥️ 서버에서 확인:

```bash
ssh -p <포트> <계정>@<서버>
ls /home/guest/<내 아이디>-deploy
/home/guest/<내 아이디>-deploy/mainApp      # 2 + 3 = 5
```

## 8-3. 서버가 외부에서 접속되지 않을 때 — self-hosted runner

GitHub 러너는 인터넷에 있으므로, 학교 방화벽 안의 서버에는 SSH 로 들어갈 수 없을 수 있다(`dial tcp …: i/o timeout`). 이때는 서버에 **self-hosted runner** 를 설치한다.

1. 🌐 저장소 **Settings › Actions › Runners › New self-hosted runner** → Linux 선택
2. 🖥️ 서버에서 화면에 나온 명령(`./config.sh …`, `./run.sh`)을 그대로 실행
3. 📝 `deploy.yml` 의 `runs-on: ubuntu-latest` → `runs-on: self-hosted`, `서버로 복사` 스텝 → `run: cp build/mainApp /home/guest/<내 아이디>-deploy/`

> ⚠️ 공개 저장소에서는 다른 사람의 PR 코드가 서버에서 실행될 수 있다. self-hosted runner 는 **비공개 저장소**에서만 쓴다.

## 규칙

- 배포 워크플로는 `on: push (main)` 만 쓴다. PR 에서는 배포하지 않는다.
- 배포 전에 테스트를 한 번 더 돌려, 실패하면 복사 스텝까지 가지 않게 한다.
- 비밀번호·키는 secret 에만 둔다. 슬라이드·README·커밋 메시지에 쓰지 않는다.
- 러너(Ubuntu)에서 빌드한 **Linux 실행 파일**을 Linux 서버에 배포한다. Windows 서버에는 그대로 실행되지 않는다.

## 체크리스트 ([실습 4])

- [ ] Secrets 4개를 등록했다.
- [ ] PR 단계에서는 Deploy 가 실행되지 않았다.
- [ ] merge 뒤 Deploy 가 ✅ 이고, 서버에서 `mainApp` 을 실행했다.

---

# 9 단계: (도전) 알림 추가 · [실습 5]

**목적** — 빌드가 실패하면 바로 알 수 있게 한다.

1. 🌐 개인 **Settings › Notifications** 의 Actions 항목에서 실패 알림(이메일) 설정을 확인한다.
2. Slack 워크스페이스에서 **Incoming Webhook** URL 을 만들고, 저장소 secret `SLACK_WEBHOOK_URL` 로 등록한다.
3. 📝 `ci.yml` 의 마지막 스텝 아래에 추가한다 (들여쓰기는 다른 `- name:` 과 같게).

```yaml
      - name: Notify Slack on failure
        if: failure()
        run: |
          curl -X POST -H 'Content-type: application/json' \
            --data '{"text":"CI 실패: ${{ github.repository }} #${{ github.run_number }}"}' \
            "${{ secrets.SLACK_WEBHOOK_URL }}"
```

4. 테스트를 깨뜨린 PR 을 올려 Slack 메시지가 오는지 확인한다.
5. 토의: 어떤 조건에서 알림을 보낼까? (실패할 때만 / 오래 걸리는 빌드가 끝났을 때 / nightly 빌드 — `on: schedule`)

---

# 부록 A. 워크플로 작성 규칙

```markdown
## GitHub Actions 워크플로 규칙 (C/C++ 프로젝트)

- 위치: `.github/workflows/<이름>.yml`. 파일 하나에 목적 하나 (ci = 빌드·테스트, sonar = 분석, deploy = 배포).
- 이벤트: 검사는 `push`(main) + `pull_request` + `workflow_dispatch`. 배포는 `push`(main) 만.
- 권한: 맨 위에 `permissions: contents: read`. 필요한 곳에만 더한다.
- 액션 버전: `@v7` 처럼 주 버전 고정. `@main` 금지.
- 시간 제한: 모든 잡에 `timeout-minutes`.
- 빌드: `cmake -S . -B build` → `cmake --build build` → 테스트 실행 파일. 내 컴퓨터에서 같은 명령으로 먼저 확인.
- 결과: 실패해도 남겨야 하는 스텝은 `if: always()`.
- 비밀 값: Settings › Secrets and variables › Actions 에 두고 `${{ secrets.이름 }}` 으로만 쓴다.
- 잡 이름을 바꾸면 Rulesets 의 필수 상태 검사 이름도 바꾼다.
```

> 💡 워크플로 문법 검사: 🖥️ `brew install actionlint` → 저장소 폴더에서 `actionlint`

# 부록 B. 자주 겪는 문제

| 증상 | 원인 / 해결 |
| --- | --- |
| push 했는데 Actions 탭에 실행이 없다 | `.github/workflows/ci.yml` 위치 확인 (`ls -a .github/workflows`). 브랜치가 `main` 인지 확인 |
| `Invalid workflow file` | YAML 들여쓰기 오류. 줄 번호 확인, 탭 금지. `actionlint` |
| `CMake Error: The source directory … does not appear to contain CMakeLists.txt` | `CMakeLists.txt` 가 저장소 최상위에 없다. `calculator/` 폴더째 올렸는지 확인 |
| `Compatibility with CMake < 3.5 has been removed` | 예전 슬라이드의 googletest `release-1.11.0` 을 썼다. 이 모듈의 `CMakeLists.txt`(1.17.0) 를 쓴다 |
| `./build/testRunner: No such file or directory` | Build 스텝이 실패했거나 실행 파일 이름이 다르다. `add_executable(testRunner …)` 확인 |
| 로컬(macOS)은 통과, CI 는 컴파일 오류 | Clang 과 GCC 의 차이. 빠진 `#include` 를 추가한다. 파일 이름 대소문자(`Sum.h` vs `sum.h`) — Linux 러너는 구분한다 |
| PR 에 `Expected — Waiting for status to be reported` | Rulesets 의 필수 검사 이름과 잡 이름(`build-test`)이 다르다 |
| `GH013: Repository rule violations found` | 6단계 규칙이 동작한 것. 브랜치 + PR 로 올린다 |
| SonarQube: `You are running CI analysis while Automatic Analysis is enabled` | 7-1 의 4번(Automatic Analysis 끄기)을 하지 않았다 |
| SonarQube: `Project not found` / 401 | `sonar.organization`, `sonar.projectKey` 값을 7-1 의 3번(메뉴 아이콘 → 프로젝트 → 프로젝트 정보)에서 다시 복사. 또는 `SONAR_TOKEN` secret 확인 |
| SonarQube: `0 C/C++/Objective-C files were analyzed` | 빌드를 Build Wrapper 로 감싸지 않았거나 `compile-commands` 경로가 틀렸다 |
| Deploy: `dial tcp …: i/o timeout` | 러너가 서버에 접속하지 못한다. 서버 방화벽/포트 확인, 또는 8-3 self-hosted runner |
| Deploy: `ssh: handshake failed: … unable to authenticate` | `SSH_USER` / `SSH_PASSWORD` secret 값 확인 |
| 서버에서 `Permission denied` 로 mainApp 실행 안 됨 | `chmod +x mainApp` |

# 부록 C. 용어 정리

| 용어 | 뜻 |
| --- | --- |
| CI / CD | 지속적 통합 / 지속적 배포 |
| 워크플로 · 이벤트 · 잡 · 스텝 · 러너 | 개념 절 참고 |
| 상태 검사 (status check) | PR·커밋에 붙는 ✅/❌. 잡 하나 = 검사 하나 |
| 규칙 집합 (ruleset) | 브랜치에 거는 규칙 묶음 (PR 필수, 상태 검사 필수 …) |
| 시크릿 (secret) | 저장소에 숨겨 둔 비밀 값. 로그에는 `***` 로 가려진다 |
| Build Wrapper | SonarQube 가 C/C++ 빌드 정보를 모으는 도구 |
| Quality Gate | SonarQube 의 통과/실패 기준 (새 코드의 버그·취약점·중복 등) |
| self-hosted runner | 내가 준비한 컴퓨터에서 잡을 실행하는 러너 |
