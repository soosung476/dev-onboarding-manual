# 02-A. Mac — Docker로 Oracle 설치

| 누가 읽나 | 걸리는 시간 | 끝나면 할 수 있는 것 |
|---|---|---|
| Mac 사용자 전원 | 30분 (다운로드 시간 포함) | 내 Mac에서 Oracle이 켜지고, `appuser` 계정이 준비된다 |

> 📖 먼저 읽기: [01. 먼저 읽기 — 구조와 규칙](01-먼저-읽기-구조와-규칙.md)
> 필요한 것: Homebrew ([설치 방법](../01-github/01-설치와-계정-설정.md#1-패키지-매니저-준비-앱스토어-같은-것)), 디스크 여유 공간 **10GB 이상**

---

## 0. 전체 그림

```
Mac
└── Docker Desktop (컨테이너를 돌려 주는 앱)
    └── team-oracle 컨테이너 (Linux + Oracle 26ai Free)
         └── FREEPDB1 (우리가 쓰는 PDB)
              └── appuser 계정 (자동 생성)
```
Mac에 Oracle을 직접 깔 수 없으니, **Linux가 들어 있는 상자(컨테이너)** 를 만들고 그 안에서 Oracle을 실행합니다.

---

## 1. Docker Desktop 설치

### ① 목표
`docker` 명령어를 쓸 수 있게 만들기

### ② 따라 하기
```bash
brew install --cask docker-desktop
```
- 비밀번호를 물으면 Mac 로그인 비밀번호 입력

설치가 끝나면 **Docker Desktop 앱을 처음 한 번 실행**해야 합니다.
1. `⌘ + 스페이스` → `Docker` 입력 → `Enter`
2. 약관 동의 (**Accept**)
3. "Use recommended settings" 선택 → **Finish** (비밀번호를 물으면 입력)
4. 로그인/회원가입 화면은 **Skip** 해도 됩니다.
5. 화면 왼쪽 아래(또는 메뉴 막대의 🐳 고래 아이콘)에 **Engine running** 이 보일 때까지 기다립니다.

> 💡 **OrbStack** 을 이미 쓰고 있다면 Docker Desktop 대신 그대로 써도 됩니다. (명령어가 똑같습니다)
> 단, OrbStack은 **회사 업무용(상업적 사용)은 유료 라이선스**가 필요하니, 회사가 구매해 주지 않았다면 Docker Desktop을 쓰세요.

### ③ ✅ 성공 확인
터미널을 **새로 열고**:
```bash
docker --version
```
```bash
docker compose version
```
두 줄 모두 버전 번호가 나오면 성공.
```bash
docker run --rm hello-world
```
`Hello from Docker!` 가 보이면 완벽합니다.

### ④ ❗ 안 되면
- `Cannot connect to the Docker daemon` → Docker Desktop 앱이 켜져 있는지 확인 (메뉴 막대 🐳). 켜진 직후라면 1분 기다렸다가 다시.
- `command not found: docker` → 터미널을 완전히 껐다가 다시 열기.

---

## 2. Oracle 컨테이너 설정 파일 만들기

### ① 목표
`~/workspace/team-oracle/docker-compose.yml` 파일 만들기

### ② 따라 하기
```bash
mkdir -p ~/workspace/team-oracle
```
```bash
cd ~/workspace/team-oracle
```

이 매뉴얼의 [`templates/oracle-docker-compose.yml`](../templates/oracle-docker-compose.yml) 을 `docker-compose.yml` 이라는 이름으로 복사합니다.

매뉴얼 저장소를 clone 해 두었다면:
```bash
cp ~/workspace/dev-onboarding-manual/templates/oracle-docker-compose.yml ~/workspace/team-oracle/docker-compose.yml
```

clone 하지 않았다면: VS Code로 `~/workspace/team-oracle` 폴더를 열고(`code .`), 새 파일 `docker-compose.yml` 을 만든 뒤 템플릿 내용을 **전부 복사해서 붙여넣고 저장**하세요.

### ③ ✅ 성공 확인
```bash
ls
```
`docker-compose.yml` 이 보이면 성공.

---

## 3. Oracle 실행하기 (처음)

### ② 따라 하기
`~/workspace/team-oracle` 폴더에서:
```bash
docker compose up -d
```
- 처음에는 이미지(약 1.5GB)를 다운로드하므로 **5~15분** 걸립니다. ☕
- `up` = 켜기, `-d` = 터미널을 붙잡지 않고 뒤에서 실행

### ③ ✅ 성공 확인
```bash
docker compose ps
```
`STATUS` 칸이 이렇게 바뀔 때까지 30초마다 다시 실행해 보세요:
```
Up 10 seconds (health: starting)   ← 준비 중
Up 2 minutes (healthy)             ← ✅ 준비 완료!
```

`healthy` 가 되면, 팀 계정으로 접속이 되는지 확인합니다:
```bash
docker exec -it team-oracle sqlplus appuser/appuser1234@localhost/FREEPDB1
```
아래처럼 `SQL>` 이 나오면 성공 🎉
```
Connected to:
Oracle AI Database 26ai Free Release 23.26.x.x.x - Develop, Learn, and Run for Free
SQL>
```
`SQL>` 에서 아래를 입력해 보세요:
```sql
SELECT user, sys_context('USERENV','CON_NAME') AS con FROM dual;
```
`APPUSER` 와 `FREEPDB1` 이 나오면 **101동(PDB)에 내 계정으로 잘 들어온 것**입니다.
```sql
exit
```
로 빠져나옵니다.

### ④ ❗ 안 되면
- 계속 `health: starting` 이고 5분이 넘었다 → 로그 확인:
  ```bash
  docker compose logs --tail 50
  ```
  `DATABASE IS READY TO USE!` 가 보이면 준비된 것입니다. 오류가 보이면 그 내용을 복사해서 질문하세요.
- `port is already allocated` / `address already in use` → 이미 1521 포트를 쓰는 다른 Oracle이 있습니다. [05. 문제 해결](05-문제해결.md#포트-1521이-이미-사용-중)
- `ORA-01017` → 계정/비밀번호 오타. 위 명령을 **복사해서** 다시 붙여넣기.

---

## 4. 매일 쓰는 명령어

모두 `~/workspace/team-oracle` 폴더에서 실행합니다.

| 하고 싶은 것 | 명령어 |
|---|---|
| Oracle 켜기 | `docker compose start` |
| Oracle 끄기 (데이터 유지) | `docker compose stop` |
| 상태 보기 | `docker compose ps` |
| 로그 보기 | `docker compose logs --tail 50` |
| SQL 명령창 열기 (appuser) | `docker exec -it team-oracle sqlplus appuser/appuser1234@localhost/FREEPDB1` |
| SQL 명령창 열기 (관리자) | `docker exec -it team-oracle sqlplus system/oracle@localhost/FREEPDB1` |

> 💡 설정 파일에 `restart: unless-stopped` 가 있어서, **Docker Desktop만 켜져 있으면 Mac을 재부팅해도 Oracle이 자동으로 켜집니다.** 직접 `stop` 한 경우에만 꺼진 채로 있습니다.

> 💡 Docker Desktop이 Mac 시작 시 자동으로 켜지게 하려면: Docker Desktop → ⚙️ Settings → General → ✅ **Start Docker Desktop when you sign in to your computer**

### ⚠️ 데이터가 지워지는 명령어
| 명령어 | 결과 |
|---|---|
| `docker compose down` | 컨테이너만 지움. **데이터(볼륨)는 남음** → `up -d` 하면 그대로 돌아옴 |
| `docker compose down -v` | 🚨 **데이터까지 전부 삭제.** DB를 완전히 처음부터 다시 만들고 싶을 때만 |

> DB를 초기화해도 괜찮습니다. 테이블은 백엔드에서 `uv run alembic upgrade head` 한 번이면 다시 만들어집니다. (테스트로 넣은 데이터만 사라짐)

---

## ✅ 체크리스트
- [ ] `docker --version` 이 나온다
- [ ] `~/workspace/team-oracle/docker-compose.yml` 이 있다
- [ ] `docker compose ps` 에서 `healthy` 가 보인다
- [ ] `sqlplus appuser/appuser1234@localhost/FREEPDB1` 로 접속했다

➡️ 다음: Docker 사용자는 **계정이 자동으로 만들어졌으므로** [03. 팀 계정 만들기](03-팀-계정과-스키마-만들기.md)의 **"Docker 사용자 확인"** 만 보고 [04. DBeaver 설치와 접속](04-DBeaver-설치와-접속.md)으로 가세요.
