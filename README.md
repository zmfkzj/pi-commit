# pi-commit

pi coding-agent의 `/commit` 확장입니다. **변경 분석 → 단일/분할 커밋 계획 → 계획 요약 → 명시적 승인 → Git 커밋**을 제공합니다.
실행하면 먼저 `pi-commit: analyzing changes and planning commits…` 시작 메시지를 표시하고, 계획 요약에는 diff를 포함하지 않습니다.
커밋 완료 결과에는 커밋한 파일 목록 없이 커밋별 짧은 해시와 메시지(subject)만 표시합니다(`Committed N commits:`).

- 하나의 파일도 서로 다른 diff hunk를 여러 커밋으로 나눌 수 있습니다.
- 의존성 순서, 전체 변경의 정확히 한 번 선택, manifest/lockfile 묶음을 검증합니다.
- 선택적으로 Keep-a-Changelog `Unreleased` 항목을 생성·병합합니다.
- 실제 Git hook과 서명 설정을 사용하며, 실패 시 임의의 대체 커밋을 만들지 않습니다.

## 실행 / 로컬 설치

확인한 환경: **pi-coding-agent 1.12.0, pi-ai 1.12.0**, Node ≥22.19, Git, Bun 1.4.2.
런타임 TS는 pi가 로드하므로 빌드가 필요 없습니다. Bun은 개발/테스트용입니다.

먼저 원하는 Git 프로젝트 디렉터리에서 일회성으로 사용하세요:

```sh
pi -e /home/arthur/Code/pi-commit/src/index.ts
```

원하는 프로젝트에 로컬 등록하려면 (이 저장소 구현 과정에서는 실행하지 않았습니다):

```sh
pi install --local /home/arthur/Code/pi-commit
```

또는 해당 프로젝트의 `.pi/settings.json`에 설정합니다. 기존 설정은 병합하세요:

```json
{ "packages": ["/home/arthur/Code/pi-commit"] }
```

프로젝트 리소스는 pi의 프로젝트 신뢰 승인이 필요합니다. `/reload` 후 `/commit`을 사용합니다.
호스트 제공 pi 패키지는 peer dependency이며 번들에 포함하지 않습니다.

## 사용법

```text
/commit
/commit --dry-run
/commit --context "인증 수정과 문서 변경을 별도 커밋으로 나눠 주세요"
/commit --model provider/model-id --no-changelog
/commit --push
/commit --submodules
/commit --submodules --push
/commit --help
```

| 인자 | 의미 |
|---|---|
| `--dry-run` | 계획 요약(diff 제외)만 표시. index/worktree/HEAD/remote를 변경하지 않음 |
| `--model provider/id` | 등록된 정확한 모델 선택. 생략하면 현재 `ctx.model` 사용 |
| `--context "내용"` | 분석·분할·메시지 작성에 추가 지시. 여러 단어는 따옴표 사용 |
| `--no-changelog` | 생성 changelog 비활성화. 기존 사용자 changelog 변경은 일반 변경으로 취급 |
| `--push` | 모든 계획 커밋 성공 후 현재 브랜치만 설정된 upstream으로 non-force push. 태그 포함 안 함 |
| `--submodules` | 변경된 하위 서브모듈(중첩 포함)도 함께 커밋. 자식부터 커밋하고 각 부모에 새 서브모듈 포인터를 커밋하며, 모든 저장소 계획을 한 번에 요약·승인. `--push`가 있을 때만 서브모듈도 push(자식 먼저) — 아래 [서브모듈](#서브모듈---submodules) 참고 |
| `--yes` | 승인 대화상자를 건너뜀 (TUI/RPC/print 모두). 파일별 계획 요약 없이 바로 실행하고 결과(커밋 메시지)만 출력하며, `--dry-run`과 함께 써도 쓰기는 없음 |
| `--help` | 도움말 |

`--model`은 pi 세션의 모델을 변경하지 않습니다. 인증/OAuth/header 처리는
`ctx.modelRegistry.streamSimple()`에 위임하며 키를 보관·출력하지 않습니다.
`/login`, `/model`, `models.json` 등 기존 pi 모델 설정을 사용하세요.

`--yes`가 없으면 TUI 및 RPC에서는 승인 대화상자가 필요하며, 취소/Escape/거절하면
저장소를 변경하지 않습니다. UI가 없는 print/JSON 모드에서는 `--yes` 없이 쓰기를 거부합니다.
`--yes`는 모든 모드에서 승인 대화상자를 건너뛰고 검증된 계획을 바로 실행합니다
(파일별 계획 요약은 `--dry-run`, 승인 대화상자, 쓰기 거부 시에만 표시되며, `--dry-run`은 `--yes`가 있어도 절대 쓰지 않음):

```sh
# 계획만 확인 (print의 확장 출력은 stderr)
pi -e /home/arthur/Code/pi-commit/src/index.ts -p '/commit --dry-run'

# 승인 대화상자 없이 쓰기를 의도적으로 승인한 경우만 사용 (비대화식 포함)
pi -e /home/arthur/Code/pi-commit/src/index.ts -p '/commit --yes --no-changelog'
```

JSON/RPC stdout에는 임의 텍스트를 쓰지 않으며, 시작 메시지·계획 요약·결과는 `pi-commit`
custom message(일반 텍스트로 렌더링)로 전달합니다. print 모드는 stderr에도 출력합니다.
네이티브 `pi commit` 하위 명령은 제공하지 않습니다.
커밋을 실행하는 경우 transcript에는 파일별 계획 요약을 남기지 않고 커밋 메시지 중심의 결과만 표시합니다.
실패/부분 성공 시에는 성공한 전체 OID, 실패 그룹, 오류, 남은 그룹, 복원 여부를 그대로 보고합니다.

## 의존성 점검 / 설치 (`/commit doctor`, `/commit install-deps`)

```text
/commit doctor        # 읽기 전용 상태 점검
/commit install-deps  # 설치 안내: 자동 설치 항목 없음, 필요한 수동 조치를 정확한 명령으로 보고
```

**하위 명령 형식을 고른 이유:** `/commit`은 위치 인자를 받지 않습니다(모든 맨 단어는
`Unknown /commit option` 오류). 따라서 첫 단어 `doctor`/`install-deps`는 기존에 유효했던 입력의 의미를
바꾸지 않습니다. 자유 텍스트는 `--context` 값으로만 들어가므로 `/commit --context doctor`는 지금도
계획 지시로 해석됩니다. 두 하위 명령은 인자를 받지 않으며(`/commit doctor --dry-run`은 오류),
첫 단어로만 자동완성에 제시됩니다. 결과는 `/commit`의 기존 출력 경로(`pi-commit` 일반 텍스트
custom message, print 모드 stderr, 경고·오류는 알림)로 표시합니다. umbrella의
`/oh-my-pi doctor|install-deps`도 같은 provider(`pi-commit`)를 `oh-my-pi-extensions:dependencies`
이벤트 채널로 호출합니다.

`doctor`가 점검하는 항목 (모두 필수, 각 프로브는 5초 제한, 아무것도 쓰지 않음):

| 항목 | 정상 | 비정상 시 |
|---|---|---|
| `git` | `git --version`이 2.31 이상 (`git rev-parse --path-format=absolute` 사용) | `error` + 플랫폼별 설치 안내 |
| Git identity | 현재 디렉터리 기준 `git var GIT_AUTHOR_IDENT`/`GIT_COMMITTER_IDENT` 성공 (저장소 로컬 설정·`GIT_AUTHOR_*` 환경변수 포함) | `error` + `git config --global user.name "Your Name"` / `user.email` 명령. 자동 감지된 identity는 `ok`이지만 설정 명령을 함께 안내 |
| Git work tree (현재 디렉터리) | `git rev-parse --show-toplevel` 성공 | 사용 시점 조건이므로 패키지 오류가 아닌 `unverified` + 확인 명령 (dubious ownership이면 `safe.directory` 안내) |
| planning model | 현재 모델이 있고 `modelRegistry.hasConfiguredAuth()`가 참 | `error` + `/model`, `/login`/API 키 안내. 키 값은 출력하지 않고 "set"/"not set"만 표시 |

npm 런타임 의존성은 없습니다(pi 패키지들은 peer dependency). 보고서 note에 이를 명시합니다.

`install-deps`는 **아무것도 자동 설치하지 않습니다**: Git 설치(sudo/시스템 패키지 관리자), Git identity
설정, 모델 자격 증명은 모두 사용자 몫이므로 `manual`과 정확한 명령으로 보고하고, 이미 갖춰진 항목은
`ok`("already available")로 표시합니다. `git config`를 임의로 쓰지 않으며 반복 실행해도 안전합니다
(동시 실행은 진행 중인 실행 하나를 공유). work tree는 설치 대상이 아니므로 `install-deps`에는 나오지 않습니다.
Git 설치 안내는 Linux(apt/dnf), macOS(`xcode-select --install`/brew), Windows(`winget`)를 구분합니다.

## 선택 및 안전 모델

1. staged 변경이 하나라도 있으면 **HEAD→index만** 계획합니다. 해당 파일의 unstaged
   수정이나 다른 untracked 파일을 몰래 포함하지 않습니다.
2. staged 변경이 없으면 tracked 수정과 nonignored untracked 파일을 읽기만 합니다.
   분석·미리보기에서 `git add`를 실행하지 않습니다.
3. 모든 계획 변경/hunk를 정확히 한 번 포함해야 합니다. 누락, 중복, 알 수 없는
   경로/hunk, 경로 탈출, 순환/알 수 없는 의존성, 잘못된 메시지를 거부합니다.
4. lockfile은 변경된 manifest와 같은 그룹에 포함합니다. 먼저 동일 디렉터리의
   manifest를 매핑 순서로, 없으면 매핑 이름·경로 정렬로 찾습니다. 대응 manifest가
   없으면 lockfile만 있는 별도 deps 그룹이 필요합니다. 대응 manifest 자체를 여러
   그룹으로 나누면 거부합니다. 자동으로 선택을 몰래 재배치하지 않습니다.
5. 전체 메시지/본문, 의존성 순서, 경로, 선택한 hunk ID/개수, 생성 changelog 대상과 항목을
   요약해 표시한 뒤 승인받습니다. diff 내용(hunk 줄, 파일 전체 diff, changelog diff)은
   표시하지 않으므로 변경 내용은 `git diff`로 직접 확인하세요. 모델이 커밋을 임의 실행할 수 없습니다.
6. HEAD, 실제 index bytes, 변경 diff와 tracked/nonignored worktree 내용의 fingerprint를
   실행 직전에 비교합니다. 생성 changelog 내용도 따로 재검사합니다.
7. 커밋별 임시 `GIT_INDEX_FILE`에 선택 내용만 구성하여 일반 `git commit`을 실행합니다.
   동일 파일의 다음 hunk는 이전 커밋의 위치 변화를 반영합니다. 실제 index의 아직
   커밋하지 않은 staged 내용과 worktree의 unstaged/제외 변경은 보존합니다.
8. 첫 커밋 이전 실패 시 원래 index와 생성 changelog를 복원합니다. hook/사용자가
   새로 수정한 changelog는 덮어쓰지 않습니다. 일부 커밋 성공 후 실패하면 즉시 중단하고
   성공 OID, 실패 그룹, 남은 그룹을 보고합니다. history reset/checkout/fallback 없음.
9. push는 `--push`가 있고 모든 계획 커밋이 성공했을 때만 수행합니다. 현재 브랜치를
   설정된 upstream remote/branch에 명시적인 non-force `HEAD:<upstream ref>`로 전송합니다.
   태그 follow, matching/mirror/force refspec 등 주변 push 설정은 비활성화합니다.
   서브모듈은 `--recurse-submodules=check`로 검사하여 참조한 커밋이 서브모듈 remote에 없으면
   거부하며, 서브모듈을 자동으로 push하지 않습니다(`--submodules --push`를 함께 준 경우만 서브모듈을 먼저 push). detached HEAD, 누락/모호/안전하지 않은 upstream이면 거부하며,
   non-fast-forward도 거부합니다. push 거부/실패를 보고하고 성공한 로컬 커밋은 그대로
   남겨 둡니다. history reset이나 자동 재시도는 하지 않습니다.
   push는 비대화형으로 실행됩니다(`GIT_TERMINAL_PROMPT=0`, POSIX에서는 제어 터미널 없는 새 세션).
   Git/ssh가 pi TUI의 터미널에서 사용자명·비밀번호·passphrase를 묻지 않고 즉시 실패하며,
   저장된 자격증명, credential helper(예: `gh auth setup-git`), askpass, ssh-agent 키는 그대로 사용됩니다.
   인증 실패 시 커밋은 로컬에 생성되었다는 사실, Git 오류 사유, 인증 설정 안내를 함께 표시합니다.

확장은 프로세스 내부에서 사용자 권한으로 동작합니다. Git hooks, signing 프로그램,
필터와 외부 프로세스는 신뢰한 사용자 코드이며 샌드박스가 아닙니다. hook이 파일/tree를
바꾸면 추가 그룹 실행을 중단할 수 있지만 그 사용자 변경을 강제 삭제하지 않습니다.
실행 중 crash/전원 장애까지 원자적인 다중 커밋 트랜잭션을 보장하지 않습니다.

## 서브모듈 (`--submodules`)

`--submodules`를 주면 현재 저장소와 함께 **변경된 하위 서브모듈(중첩 서브모듈까지 재귀적으로)**을 커밋합니다.
옵션이 없으면 기존 동작 그대로입니다(dirty-only 서브모듈은 여전히 거부, 서브모듈 push 없음). 이 거부는 계획 전에 일어나며,
오류(`Dirty submodule "…" has no new commit; commit inside the submodule first, or rerun with --submodules …`)는
`--submodules`로 다시 실행하면 그 서브모듈(과 변경된 중첩 서브모듈)을 먼저 커밋한 뒤 부모가 새 포인터를 기록한다고 안내합니다.
예: `pi -p '/commit --push --yes --submodules'`는 자식 커밋 → 부모 포인터 커밋 → 자식 push → 부모 push 순서입니다.

- **대상 찾기**: 각 저장소 index의 gitlink(모드 160000) 중 체크아웃된 서브모듈(디렉터리가 자기 work tree의 최상위)만
  봅니다. 초기화되지 않은 서브모듈(빈/없는 디렉터리)은 로컬 변경이 있을 수 없으므로 건너뛰며, 자동 초기화나 브랜치
  전환은 하지 않습니다. symlink 경로 등 그 밖의 배치는 쓰기 전에 오류로 거부합니다. 서브모듈의 변경 여부는 그 저장소
  자체의 스냅샷(기존 staged/worktree 규칙, ignored 파일 제외)으로 판단하며 `.gitmodules`의 `ignore=` 설정에 좌우되지 않습니다.
  index에 gitlink로 등록되지 않은 중첩 Git 저장소(`git submodule add` 없이 clone한 디렉터리)는 서브모듈이 아니므로
  쓰기 전에 `Unsupported/unsafe Git path "…/"` 오류로 거부합니다(`git submodule add` 후 다시 실행).
- **계획과 승인**: 변경된 모든 저장소를 자식 → 부모 순서로 각각 기존 방식대로 계획·changelog 병합·검증한 뒤,
  하나의 계획 요약(`pi-commit plan (--submodules)`: 저장소 순서, 저장소별 브랜치/모드/그룹/파일, diff 없음)과
  **한 번의 승인**(또는 `--yes`)으로 실행합니다. 어느 저장소든 계획·검증이 실패하면 아무것도 쓰지 않습니다.
  `--dry-run`, 취소, UI 없는 거부도 모든 저장소에 쓰기가 없습니다.
- **포인터 커밋**: 이번 실행에서 커밋되는 자식의 gitlink는 부모 계획에 whole-file 변경으로 들어가고(계획 요약에
  `submodule pointer -> its new HEAD from this run` 표시), 실행 시 자식의 새 HEAD로 기록됩니다. 부모가 staged 모드여도
  이 포인터는 포함되며(사용자가 요청한 변경), 부모의 다른 unstaged/untracked 변경은 기존대로 제외됩니다. staged 모드에서도
  실제 index에 커밋된 포인터를 기록하므로 포인터가 되돌려진 채 stage되어 남지 않습니다.
- **실행과 안전장치**: 자식부터 저장소별로 기존 drift-guarded executor를 실행합니다. 부모의 fingerprint는 이번에
  커밋될 자식 gitlink 경로의 상태만 제외하고 HEAD·index bytes·다른 모든 경로를 그대로 검사합니다(자식 내용은 자식의
  executor가 검사). 부모 커밋 직전에 자식 HEAD가 이번 실행이 만든 커밋인지 확인하고, 커밋 후 부모 커밋이 그 OID를
  기록했는지 다시 확인합니다. 한 저장소가 실패하면(hook 실패, drift, HEAD 이동 등) 즉시 멈추고 이후 저장소(부모)는
  커밋하지 않으며, 이미 만든 커밋은 되돌리지 않고 저장소별 결과·`Not committed:` 목록과 함께 오류로 보고합니다.
- **push (`--submodules --push`)**: 모든 저장소의 커밋이 성공한 뒤에만, 자식 → 부모 순서로 저장소마다 기존과 같은
  upstream 전용·non-force·비대화형·`--recurse-submodules=check` push를 합니다. push 대상은 두 종류입니다.
  - **이번에 커밋한 저장소**: 항상 push합니다.
  - **이미 커밋돼 있던 push 전용 의존 저장소(깊이 제한 없음)**: push될 커밋이 참조하는 서브모듈 커밋이 그 서브모듈의
    어느 remote-tracking ref에도 없으면 그 서브모듈을 부모보다 먼저 push합니다. 참조 대상은 push 대상 브랜치의
    upstream에 아직 없는 기존 로컬 커밋들과 이번에 기록할 포인터(worktree 모드는 서브모듈 HEAD, staged 모드는 stage된
    포인터)입니다. Git의 `--recurse-submodules=check`가 거부할 기준과 같으며, 같은 규칙을 그 서브모듈의 커밋에도
    재귀적으로 적용하므로 중첩 깊이와 무관하게, 커밋이 이번 실행 전에 만들어졌든 이번 실행에서 만들어졌든 똑같이
    동작합니다. 이미 remote에 있는 커밋만 참조하면 그 서브모듈은 push하지도 검사하지도 않습니다(detached여도 무방,
    브랜치의 다른 새 커밋도 publish하지 않음). 계획 요약에 `Also pushed first …`와 `Push order: …`로 표시됩니다.

  push 대상이 여러 개면 **커밋 전에** 모든 대상의 브랜치/upstream을 검사해, detached HEAD나 upstream 누락이 있으면
  (최상위 저장소 포함, 어느 깊이든) 아무것도 쓰지 않고 거부합니다. push가 하나라도 실패하면 거기서 멈추고 부모는
  push하지 않으며, 이미 push한 저장소(`Already pushed:`)와 남은 저장소(`Not pushed:`)를 보고합니다.
  `--push`가 없으면 어떤 저장소도 push하지 않습니다.
- **detached HEAD 서브모듈**: `--push` 없이는 커밋을 허용하되 계획 요약에 `Branch: DETACHED HEAD`로 표시합니다
  (새 커밋은 HEAD와 부모 포인터만 참조). `--push`와 함께면 그 저장소를 push해야 할 때 위 사전 검사에서 거부됩니다.
- 서브모듈 작업이 없으면(변경된 서브모듈도, 먼저 push해야 할 의존 서브모듈도 없으면) 일반 `/commit`과 같은 단일 저장소 실행입니다.
- 다른 옵션은 모든 저장소에 똑같이 적용됩니다(`--context`, `--model`, `--no-changelog`; changelog는 저장소마다 생성).

## Changelog

모델이 사용자 영향이 있는 그룹에 `changelogEntry`를 제안한 경우에만 생성합니다.
root의 `CHANGELOG.md`/대소문자·하이픈 변형을 감지하며, 없으면 `CHANGELOG.md`를
새로 생성할 대상으로 제안합니다(계획 요약에는 대상 파일명과 그룹별 항목만 표시). `Added:`, `Fixed:` 등의 접두사를 지원하며 기본 카테고리는
`Changed`입니다. `Unreleased` 내 중복을 제거하고 기존 본문/버전 기록/개행 방식을
삽입 영역 밖에서 그대로 보존합니다. **최종 의존성 순서 그룹**에 전체 생성 항목을 포함합니다.

변경 중인 changelog (staged 모드에서 제외된 unstaged 수정 포함), ignored 대상,
symlink/non-UTF8 changelog는 자동 병합을 거부합니다. `--no-changelog`를 사용하거나
사용자 변경을 먼저 마무리하세요. dry-run에는 파일 생성·수정이 없습니다.

## 제약 및 검증 범위

- 새 파일/삭제/이름 변경/바이너리/모드 변경/서브모듈은 보수적으로 전체 파일 선택만 허용합니다.
  비UTF8 파일 내용도 whole-file-only입니다. 비UTF8 경로와 역슬래시 경로는 거부합니다.
- 계획 대상 내부에서는 전체 변경을 커버해야 합니다. 일부 hunk만 제외하려면 먼저 원하는
  내용만 사용자가 stage하세요. GUI식 체크박스 선택/메시지 편집기는 없으며 모델 계획을
  검토·취소 후 `--context`로 다시 생성합니다.
- 서브모듈 포인터 변경은 지원하지만 dirty-only 서브모듈은 먼저 내부 커밋을 요구합니다(`--submodules`를 쓰면 함께 커밋).
  `--submodules`의 부모 커밋은 저장소마다 별도 커밋이며 여러 저장소에 걸친 원자적 트랜잭션은 아닙니다.
  index conflict는 먼저 해결해야 합니다.
- read-only 스냅샷에는 전체 tracked/nonignored 내용 hash 비용이 있습니다. 모델 응답 검증은 최대 3회,
  전체 모델 작업 제한은 기본 300초입니다. 모델 출력은 모델 최대치 안에서 최대 32,768 토큰까지 허용합니다
  (수백 개 파일 계획용, 모델 최대치가 8,192 미만이면 기존처럼 8,192).
  hunk로 분할 가능한 diff 내용은 모델에 `git_hunk`로 한 번만 전달하고(`git_file_diff`에는
  중복하지 않음), 큰 whole-file-only 파일은 모델용으로 요약/잘라서 전달합니다(실행은
  전체 diff 사용).
- **큰 변경 집합**: 계획 증거 예산은 최대 1 MB이며, 모델의 context window가 작으면
  (응답·재시도 여유분을 뺀 뒤 토큰당 약 4바이트로 계산) 더 낮아집니다(최소 64 KB).
  예산 안이면 증거를 그대로 보냅니다. 넘으면 거부하지 않고 **압축 증거**로 전체를 한 번에
  계획합니다: 모든 파일 경로·상태·hunk ID/헤더는 그대로 두고, 각 hunk와 whole-file diff
  내용만 예산에 맞는 같은 크기(바이트)까지 앞부분만 보여 줍니다(잘린 항목에는
  `truncated`/잘림 표시가 붙고, 모델에도 가려진 내용을 읽은 것처럼 쓰지 말라고 지시합니다).
  모델 호출 전에 `pi-commit: the change set has ~N KB of planner evidence … condensed evidence …`
  경고를 출력하고, 계획 요약(`--dry-run`, 승인 대화상자)에도 `Evidence: CONDENSED …` 줄을 표시합니다.
  커버리지·lockfile·의존성 검증과 실행은 원래의 전체 스냅샷/diff 기준이라 파일이 빠지지 않습니다.
  재시도 피드백은 약 8,000자로 제한되며 생략한 오류 수와 코드를 함께 알립니다.
  경로·상태·hunk 헤더 같은 메타데이터만으로도 예산을 넘으면(예: 수만 개 파일) 모델 호출 전에
  거부하며, 오류에 가장 큰 파일 목록과 일부만 stage(`git add <경로>` 후 `/commit`)하라는 안내를 표시합니다.
  압축 증거로 만든 계획은 모델이 일부 내용만 본 결과이므로 `--dry-run`으로 먼저 확인하는 것을 권장합니다.
- 단일 root changelog만 처리하며 monorepo 여러 changelog/release 배포는 지원하지 않습니다.
- legacy llm-git/backend/cache 및 upstream 전체 8400 LOC vendoring은 포함하지 않습니다.
- **실제 터미널 UI 조작, live LLM provider/OAuth 호출은 검증하지 않았습니다.**
  모델 응답은 deterministic mock으로 검사했습니다. public pi API 타입 검사 및
  실제 Node+jiti `DefaultResourceLoader` source-only 로딩은 통과했습니다.

## 개발 / 테스트

```sh
cd /home/arthur/Code/pi-commit
bun install --ignore-scripts
bun run typecheck
bun test
```

테스트는 `mkdtemp` Git 저장소와 로컬 bare remote만 사용합니다. 사용자의 프로젝트에
커밋하거나 push하지 않습니다. 주요 검증: staged/unstaged 보존, 빈 index 분석,
동일 파일 순방향/역방향 hunk 분할, 의존성/cycle/lockfile, 특수 경로, 신설/삭제/rename/
binary/mode/submodule, drift, dry-run/cancel/no-confirm, hook 첫/후속 실패, `--submodules`(중첩 서브모듈 커밋 순서·포인터,
staged 부모/자식, push/no-push와 로컬 bare remote ref, push 사전 거부·자식 push 실패 전파, 자식 hook/계획 실패, 부모 drift,
이미 커밋된 깊은 의존 서브모듈의 재귀 push·사전 거부·실패 전파, staged 포인터 기준, 이미 publish된 커밋은 push 안 함),
changelog 보존·merge, 모델 실패/재시도, 공개 pi loader smoke, `doctor`/`install-deps`
(격리된 `HOME`/`GIT_CONFIG_GLOBAL`과 가짜 `git` 스크립트, 실제 설정·설치 없음).

주요 코드: `src/git/`, `src/plan/`, `src/changelog/`, `src/command/`, `src/ui/`.

## 라이선스 / 출처

MIT. oh-my-pi의 일부 프롬프트/분할 검증/changelog 개념을 고정 revision
`2a7db746ff9774180e2f81cc1f3fdd8c925269be`에서 선택적으로 재사용·적응했습니다.
독립적으로 원본 LICENSE를 조회·검증했습니다. 전체 upstream MIT 고지, 원본 경로,
license hash는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 있습니다.
Git 엔진은 Rust backend 대신 별도로 작성한 안전한 TypeScript 구현입니다.
