# 모듈 M11 — GitHub Actions로 계산기(C++) CI/CD 만들기

> 상태: 초안 · 담당: 이선아 교수
> 강의 자료: `week13/3-2. CICD_GitHubActions.pptx` (Chapter 03-2 CI/CD with GitHub Actions)
> 검증 기준: `actions/checkout@v7` · `actions/upload-artifact@v7` · `SonarSource/sonarqube-scan-action@v8` · `appleboy/scp-action@v1` · CMake 3.28 · GCC 13 · googletest 1.17.0 · `ubuntu-latest` (2026-11)
> 로컬 확인: `calculator/` 를 Ubuntu 24.04 + CMake 3.28 + GCC 13 에서 구성·빌드·테스트(성공/실패) 확인. 워크플로 YAML 은 문법(파싱) 확인

## 목적

강의 자료의 C++ 예제(`sum` 계산기)에 **GitHub Actions** 로 CI/CD 를 붙인다. M09(할 일 앱, Node.js)와 같은 흐름을 **컴파일 언어(C++ / CMake / googletest)** 로 해 본다.

이 모듈을 마치면 다음을 할 수 있다.

- 계산기 예제를 GitHub 저장소에 올리고, **push · PR 마다 CMake 빌드와 googletest 가 자동 실행**되게 한다.
- Actions 탭에서 실행 결과와 로그를 읽고, **실패한 테스트를 찾아** 고친다.
- **브랜치 규칙(ruleset)** 으로 빌드·테스트가 통과하지 않은 PR은 `main` 에 합칠 수 없게 한다.
- **SonarQube Cloud** 로 PR마다 C/C++ 정적 분석을 한다.
- `main` 에 합쳐지면 실행 파일을 **SSH 로 실습 서버에 자동 배포(CD)** 한다.

## 강의 슬라이드와 단계 대응

| 슬라이드 단계 | 실습 | 이 모듈 |
| --- | --- | --- |
| 0. 사전 준비 | — | GUIDE 1~2단계 |
| 1. 첫 워크플로 작성 · 2. 실행 확인 | — | GUIDE 3~4단계 |
| 3. 테스트 실패와 수정 | [실습 1] CI 워크플로 만들기 | GUIDE 5단계 · SAMPLE 3단계 |
| 4. PR 상태 체크 · 5. 브랜치 보호 규칙 | [실습 2] PR 상태 체크와 브랜치 보호 | GUIDE 6단계 · SAMPLE 4단계 |
| 6. SonarQube Cloud | [실습 3] 정적 분석 연동 | GUIDE 7단계 · SAMPLE 5단계 |
| 7. SSH 자동 배포 | [실습 4] merge 시 자동 배포 | GUIDE 8단계 · SAMPLE 6단계 |
| 8. 알림 추가 | [실습 5] 알림 추가 | GUIDE 9단계 (도전) |

## 한눈에 보는 흐름

```
 내 컴퓨터                       GitHub                               러너 (ubuntu-latest)
 ─────────                      ──────                               ────────────────────
 코드 수정 → git push ────────► 이벤트 (push / pull_request)
                                ci.yml ─────────────────────────────► job: build-test
                                                                       ① checkout
                                                                       ② cmake -S . -B build   (googletest 내려받기)
                                                                       ③ cmake --build build
                                                                       ④ ./build/testRunner
                                sonar.yml ──────────────────────────► job: sonarqube (Build Wrapper → SonarQube Cloud)
                                ✅ / ❌ 표시 ◄──────────────────────── 결과 보고
 PR 화면에서 확인 ◄────────────  ❌ 이면 브랜치 규칙이 merge 를 막음
                                main 에 합쳐지면 deploy.yml ─────────► job: deploy → scp → 실습 서버
```

## 모듈 구성

| 파일 / 폴더 | 역할 | 언제 쓰나 |
| --- | --- | --- |
| [README.md](README.md) | 모듈 소개, 목표, 준비물, 품질 기준 (지금 이 문서) | 가장 먼저 |
| [GUIDE.md](GUIDE.md) | 개념 + 단계별 **목적·입력·규칙·산출물·체크리스트** | 단계별로 CI/CD 만들기 |
| [SAMPLE.md](SAMPLE.md) | 완성한 CI/CD 를 **돌려 보고 동작을 확인**하는 시나리오 (성공·실패·PR 차단·분석·배포) | GUIDE 6단계 이후 |
| [calculator/](calculator/) | 시작용 계산기 예제 (CI 없음). 강의 슬라이드의 예제 코드 | GUIDE 1단계에서 복사 |
| [workflows/](workflows/) | 완성본 워크플로 `ci.yml`, `sonar.yml`, `deploy.yml` | 막혔을 때 비교용 |

> 💡 추천 학습 순서: README → GUIDE 1~6단계 → SAMPLE 1~4단계 → GUIDE 7~8단계 + SAMPLE 5~6단계 → (도전) GUIDE 9단계

## 사전 준비물

| 항목 | 버전/조건 | 확인 명령 |
| --- | --- | --- |
| GitHub 계정 | 무료 계정 | https://github.com 로그인 |
| Git | 2.x | `git --version` |
| GitHub CLI `gh` | 로그인 완료 (`gh auth login`) | `gh --version`, `gh auth status` |
| CMake | 3.16 이상 | `cmake --version` |
| C++ 컴파일러 | C++17 지원 (macOS: Xcode Command Line Tools / Windows: MinGW-w64 / Linux: g++) | `c++ --version` |
| SonarQube Cloud 계정 | GitHub 계정으로 로그인 (7단계) | https://sonarcloud.io |
| 실습 서버 계정 | 교수자가 안내하는 SSH 주소·포트·계정 (8단계) | `ssh -p <포트> <계정>@<서버>` |

> 💡 macOS: `xcode-select --install` (컴파일러), `brew install cmake gh`. Windows: 강의 자료 「사전 준비」의 CMake · MinGW 설치를 따른다. 러너(`ubuntu-latest`)에는 CMake 와 GCC 가 이미 설치되어 있으므로 **내 컴퓨터 설치는 로컬 확인용**이다.

> 💰 공개(public) 저장소의 GitHub Actions 는 무료다. SonarQube Cloud 도 공개 저장소 분석은 무료다. 이 실습은 **공개 저장소**로 진행한다.

## 산출물 4종 (체크리스트)

- [x] 가이드 — [GUIDE.md](GUIDE.md) 단계 목적·입력·산출물·체크리스트
- [x] 규칙 — 워크플로 작성 규칙(최소 권한, 버전 고정, 시간 제한, 비밀 값은 secrets) + 브랜치 규칙(ruleset) + [부록 A](GUIDE.md#부록-a-워크플로-작성-규칙)
- [x] 자동화 — [workflows/ci.yml](workflows/ci.yml) (CI), [workflows/sonar.yml](workflows/sonar.yml) (정적 분석), [workflows/deploy.yml](workflows/deploy.yml) (CD)
- [x] 샘플 — [calculator/](calculator/) 시작 코드 + [SAMPLE.md](SAMPLE.md) 성공·실패·차단·분석·배포 시나리오

## 품질 기준

동작하는 샘플 또는 재현 가능한 프롬프트가 반드시 첨부되어야 하며, 문서는 따라 하면 되는 수준이어야 한다.

이 모듈의 완료 기준:

- [ ] 내 GitHub 계정에 `my-calculator-ci` 공개 저장소가 있고 `.github/workflows/ci.yml` 이 들어 있다.
- [ ] Actions 탭에 `build-test` 가 **초록색 ✅** 으로 끝난 실행이 있다.
- [ ] 테스트를 일부러 깨뜨린 PR이 **❌ 로 표시되고 합치기 버튼이 막힌** 것을 확인했다.
- [ ] 고친 뒤 ✅ 가 되어 PR을 합쳤다.
- [ ] README 에 CI 배지가 보인다.
- [ ] SonarQube Cloud 에 분석 결과(Quality Gate)가 보인다.
- [ ] (서버 접속이 가능한 경우) PR 을 합친 뒤 실습 서버에 `mainApp` 이 배포되었다.

## 알아 둘 점 (강의 자료 Jenkins 버전·인터넷 자료와의 차이)

| 예전 자료에서 보이는 것 | 이 모듈 (2026-11) |
| --- | --- |
| Jenkins 설치, JDK, Credential, ngrok, Webhook | 모두 필요 없다. 워크플로 파일 하나로 끝난다 |
| `CMakeLists.txt` 의 `GIT_TAG release-1.11.0` + `FetchContent_Populate` | googletest **1.17.0** 을 `FetchContent_MakeAvailable` 로 가져온다. 1.11.0 은 최신 CMake 4.x 에서 구성 오류가 날 수 있다 |
| `actions/checkout@v4` | **`@v7`** 이 최신이다 |
| `sonarcloud-github-c-cpp` 액션 | 더 이상 쓰지 않는다(deprecated). **`sonarqube-scan-action` + `install-build-wrapper`** 를 쓴다 |
| 로컬 SonarQube (`localhost:9000`) | 러너가 내 PC 에 접속할 수 없으므로 **SonarQube Cloud** 를 쓴다 |
| Settings › Branches › Branch protection rules | 지금도 있지만 **Settings › Rules › Rulesets** 를 쓴다 |
| 서버 비밀번호를 설정 화면·노트에 적기 | **Settings › Secrets and variables › Actions** 에만 넣는다 |

## 참고 자료

- GitHub Actions 문서(한국어): https://docs.github.com/ko/actions
- 워크플로 문법: https://docs.github.com/ko/actions/reference/workflows-and-actions/workflow-syntax
- 규칙 집합(Rulesets): https://docs.github.com/ko/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/managing-rulesets-for-a-repository
- 상태 배지: https://docs.github.com/ko/actions/how-tos/monitor-workflows/add-a-status-badge
- GoogleTest CMake 빠른 시작: https://google.github.io/googletest/quickstart-cmake.html
- SonarQube scan action: https://github.com/SonarSource/sonarqube-scan-action
- SonarQube Cloud C/C++ 분석: https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/languages/c-family/running-the-analysis
- scp-action: https://github.com/appleboy/scp-action
- self-hosted runner: https://docs.github.com/ko/actions/hosting-your-own-runners
- M09 모듈(할 일 앱 CI): [../M09-git-action-ci/README.md](../M09-git-action-ci/README.md)
