# 01-02. Git 명령어 사전

| 누가 읽나 | 걸리는 시간 | 끝나면 할 수 있는 것 |
|---|---|---|
| 전원 (처음엔 1~3장만, 나머지는 필요할 때 찾아보기) | 40분 | 혼자서 브랜치 만들기 → 커밋 → push 를 할 수 있다 |

---

## 1. 먼저 그림으로 이해하기 — Git의 4개 공간

```
 [작업 폴더]  ──git add──▶  [스테이징]  ──git commit──▶  [내 컴퓨터 저장소]  ──git push──▶  [GitHub]
  (파일 수정)               (택배 상자)                  (세이브 기록)                    (원격 저장소)
                                                                         ◀──git pull──
```

| 공간 | 설명 | 비유 |
|---|---|---|
| 작업 폴더 (Working Directory) | 내가 VS Code에서 고치는 실제 파일들 | 책상 위 |
| 스테이징 (Staging Area) | "이번 커밋에 넣을 파일"을 모아 둔 곳 | 택배 상자에 담음 |
| 로컬 저장소 (Local Repository) | 커밋(세이브 기록)이 쌓이는 곳. 내 컴퓨터 안 | 택배 상자를 테이프로 봉함 |
| 원격 저장소 (Remote, `origin`) | GitHub. 팀원과 공유되는 곳 | 택배를 보냄 |

**핵심: 파일을 고치기만 하면 아무 일도 일어나지 않습니다.** `add → commit → push` 3단계를 거쳐야 팀원에게 보입니다.

---

## 2. 하루 작업 루틴 (이것만 외우면 됩니다)

> 아래 예시는 노션 태스크 ID가 `DEV-12`, 작업 내용이 "로그인 화면" 인 경우입니다.

### 🌅 아침 — 작업 시작
```bash
cd ~/workspace/저장소이름
```
```bash
git switch develop
```
```bash
git pull
```
→ 팀원들이 어제 합친 최신 코드를 받습니다.

```bash
git switch -c feature/DEV-12-login-page
```
→ 내 작업용 브랜치를 새로 만들고 그 브랜치로 이동합니다. (브랜치 이름 규칙은 [04. 브랜치 전략과 PR](04-브랜치-전략과-PR.md#2-브랜치-이름-규칙))

### ☀️ 낮 — 작업하면서 수시로 저장
코드를 고친 뒤, **기능 하나가 완성될 때마다**:
```bash
git status
```
→ 어떤 파일이 바뀌었는지 확인 (빨간색 = 아직 상자에 안 담음)

```bash
git add .
```
→ 바뀐 파일 전부를 상자에 담기 (`.` = 지금 폴더 전체)

```bash
git status
```
→ 초록색으로 바뀌었는지 확인. **`.env` 같은 비밀 파일이 들어 있지 않은지 꼭 확인!**

```bash
git commit -m "feat: 로그인 화면 UI 추가 (DEV-12)"
```
→ 세이브! 메시지 규칙은 [03. 커밋 메시지 규칙](03-커밋-메시지-규칙.md)

### 🌇 저녁 — GitHub에 올리기
```bash
git push -u origin feature/DEV-12-login-page
```
→ 이 브랜치를 **처음** 올릴 때만 `-u origin 브랜치이름` 을 붙입니다. 두 번째부터는:
```bash
git push
```

> 💡 **작업이 덜 끝났어도 퇴근 전에는 push 하세요.** 컴퓨터가 고장 나도 코드가 GitHub에 남아 있습니다.

### ✅ 작업 완료 — PR 올리기
GitHub 저장소 페이지에 가면 노란 배너 **`Compare & pull request`** 버튼이 보입니다. 자세한 방법은 [04. 브랜치 전략과 PR](04-브랜치-전략과-PR.md#4-pr-올리는-법)

---

## 3. 상황별 명령어 사전

### 📥 시작하기

| 하고 싶은 것 | 명령어 |
|---|---|
| GitHub 저장소를 내 컴퓨터로 받기 | `git clone git@github.com:회사/저장소.git` |
| 지금 폴더를 새 Git 저장소로 만들기 (거의 안 씀) | `git init` |
| 연결된 GitHub 주소 보기 | `git remote -v` |

### 👀 상태 보기 (자주, 많이 쓰세요. 아무것도 바꾸지 않아서 안전합니다)

| 하고 싶은 것 | 명령어 |
|---|---|
| 지금 상태 (어느 브랜치, 뭐가 바뀌었나) | `git status` |
| 무엇을 고쳤는지 줄 단위로 보기 | `git diff` |
| 상자에 담은 것(스테이징)의 변경 보기 | `git diff --staged` |
| 커밋 기록 보기 (한 줄씩) | `git log --oneline` |
| 커밋 기록을 그래프로 보기 | `git log --oneline --graph --all` |
| 특정 커밋에서 뭐가 바뀌었는지 | `git show 커밋번호` |
| 이 줄을 누가 마지막으로 고쳤나 | `git blame 파일이름` |

> 💡 `git log` 화면에서 빠져나오려면 `q` 를 누르세요.

### 💾 저장하기

| 하고 싶은 것 | 명령어 |
|---|---|
| 특정 파일만 상자에 담기 | `git add 파일경로` |
| 바뀐 파일 전부 담기 | `git add .` |
| 상자에서 다시 빼기 (파일 내용은 그대로) | `git restore --staged 파일경로` |
| 커밋하기 | `git commit -m "type: 메시지"` |
| 긴 커밋 메시지 쓰기 (에디터가 열림) | `git commit` |

### 🌿 브랜치

| 하고 싶은 것 | 명령어 |
|---|---|
| 내 컴퓨터의 브랜치 목록 | `git branch` |
| GitHub 브랜치까지 전부 보기 | `git branch -a` |
| 새 브랜치 만들고 이동 | `git switch -c feature/DEV-12-login-page` |
| 다른 브랜치로 이동 | `git switch develop` |
| GitHub에 있는 팀원 브랜치 가져와서 이동 | `git fetch` 후 `git switch 브랜치이름` |
| 다 쓴 브랜치 삭제 (머지된 것만) | `git branch -d 브랜치이름` (Squash and merge 한 브랜치는 `-D`, [04. 머지하기](04-브랜치-전략과-PR.md#6-머지하기) 참고) |
| GitHub에서 지워진 브랜치를 목록에서 정리 | `git fetch --prune` |

> ⚠️ **브랜치를 옮기기 전에는 커밋하거나 stash 하세요.** 커밋 안 한 변경이 있으면 Git이 이동을 거부하거나, 변경이 따라 넘어갑니다.

### 🔄 주고받기

| 하고 싶은 것 | 명령어 |
|---|---|
| 내 커밋 올리기 (처음) | `git push -u origin 브랜치이름` |
| 내 커밋 올리기 (두 번째부터) | `git push` |
| GitHub의 최신 내용 받아서 합치기 | `git pull` |
| GitHub 정보만 받아오기 (합치지는 않음, 안전) | `git fetch` |
| 내 브랜치에 develop 최신 내용 합치기 | `git switch develop` → `git pull` → `git switch 내브랜치` → `git merge develop` |

### ⏸️ 잠깐 치워두기 (stash)

"작업 중인데 급하게 다른 브랜치로 가야 해요!" 할 때 씁니다.

| 하고 싶은 것 | 명령어 |
|---|---|
| 지금 변경을 임시 서랍에 넣기 | `git stash -u` (`-u` = 새로 만든 파일도 포함) |
| 서랍 목록 보기 | `git stash list` |
| 서랍에서 꺼내기 | `git stash pop` |

### ↩️ 되돌리기 (조심!)

| 상황 | 명령어 | 위험도 |
|---|---|---|
| 파일 수정을 취소 (마지막 커밋 상태로) | `git restore 파일경로`<br>(이미 add 했다면 `git restore --staged --worktree 파일경로`) | ⚠️ 수정 내용 사라짐 |
| 방금 한 커밋 메시지 오타 수정 (**push 전에만**) | `git commit --amend -m "새 메시지"` | 🟡 |
| 방금 커밋에 파일 하나 빠뜨림 (**push 전에만**) | `git add 빠진파일` → `git commit --amend --no-edit` | 🟡 |
| 마지막 커밋 취소, 변경은 남기기 (**push 전에만**) | `git reset --soft HEAD~1` | 🟡 |
| 이미 push 한 커밋 되돌리기 | `git revert 커밋번호` | 🟢 안전 (되돌리는 커밋이 새로 생김) |

> 🚨 **push 한 커밋에는 `--amend`, `reset` 을 쓰지 마세요.** 팀원의 기록과 어긋나서 큰 사고가 납니다. push 한 것은 항상 `git revert`.
> 자세한 사고 대처는 [05. 충돌과 사고 대처](05-충돌과-사고-대처.md)

---

## 4. 직접 연습하기 (10분)

팀 저장소를 망칠까 걱정된다면 **연습용 저장소**에서 먼저 해 보세요.

1. GitHub 우측 상단 `+` → **New repository** → 이름 `git-practice`, **Private**, **Add README** 를 **On** (예전 화면은 ✅ **Add a README file** 체크) → **Create repository**
2. 터미널:
```bash
cd ~/workspace
```
```bash
git clone git@github.com:내Username/git-practice.git
```
```bash
cd git-practice
```
```bash
git switch -c feature/DEV-1-hello
```
3. VS Code로 `hello.txt` 파일을 만들고 `안녕하세요` 라고 저장 (또는 `code .` 으로 VS Code 열기)
```bash
git status
```
```bash
git add .
```
```bash
git commit -m "feat: 인사 파일 추가 (DEV-1)"
```
```bash
git push -u origin feature/DEV-1-hello
```
4. GitHub 페이지 새로고침 → **Compare & pull request** → **Create pull request** → **Merge pull request** → **Confirm merge**
5. 내 컴퓨터로 돌아와서:
```bash
git switch main
```
```bash
git pull
```
```bash
git log --oneline
```
✅ 방금 한 커밋이 목록에 보이면 한 바퀴 완주 성공 🎉

---

## 5. 하지 말아야 할 것 TOP 5

| ❌ 하지 말 것 | 왜? | ✅ 대신 |
|---|---|---|
| `main`, `develop` 에 직접 커밋·push | 검토 안 된 코드가 모두에게 퍼짐 | 항상 `feature/` 브랜치에서 작업 → PR |
| `git push --force` | 팀원의 커밋을 지워 버릴 수 있음 | 막히면 질문하기 |
| `.env`, 비밀번호, `node_modules`, `.venv` 커밋 | 보안 사고 / 저장소가 수백 MB로 커짐 | `.gitignore` 확인, `git status` 로 확인 후 add |
| 하루 종일 작업하고 커밋 1번 | 문제가 생기면 어디서 생겼는지 모름 | 기능 단위로 작게 자주 커밋 |
| 무슨 뜻인지 모르는 명령어를 인터넷에서 복붙 | 되돌릴 수 없는 명령어가 많음 | 이 문서에 없는 명령어는 먼저 질문 |

---

## ✅ 체크리스트
- [ ] Git의 4개 공간(작업 폴더 → 스테이징 → 로컬 → GitHub)을 설명할 수 있다
- [ ] 하루 작업 루틴(switch → pull → switch -c → add → commit → push)을 해 봤다
- [ ] 연습 저장소에서 PR 머지까지 한 바퀴 돌았다

➡️ 다음: [03. 커밋 메시지 규칙](03-커밋-메시지-규칙.md)
