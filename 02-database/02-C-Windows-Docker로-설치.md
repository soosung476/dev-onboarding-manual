# 02-C. Windows — Docker로 Oracle 설치

| 누가 읽나 | 걸리는 시간 | 끝나면 할 수 있는 것 |
|---|---|---|
| Docker를 쓰는 Windows 사용자 | 40분 (재부팅·다운로드 포함) | 내 PC의 Docker 안에서 Oracle이 켜지고 `appuser` 계정이 준비된다 |

> 📖 먼저 읽기: [01. 먼저 읽기 — 구조와 규칙](01-먼저-읽기-구조와-규칙.md)
> 필요한 것: 디스크 여유 공간 **15GB 이상**, 메모리 **8GB 이상** (16GB 권장)
>
> 💡 Mac 사용자의 [02-A](02-A-Mac-Docker로-설치.md)와 **설정 파일이 완전히 같습니다.** 다른 건 Docker 설치 방법뿐입니다.

---

## 1. WSL2 설치 (Docker의 바탕)

Docker Desktop은 Windows 안에 작은 Linux(**WSL2**)를 깔아서 그 위에서 돌아갑니다.

### ② 따라 하기
1. `⊞ Windows` 키 → `터미널` 검색 → **마우스 오른쪽 → 관리자 권한으로 실행**
2. 아래 입력:
```powershell
wsl --install
```
3. 설치가 끝나면 **PC를 재부팅**합니다.
4. 재부팅 후 Ubuntu 창이 뜨고 사용자 이름/비밀번호를 물으면 아무거나(영어) 정해서 입력합니다. (Docker에는 영향 없음)

### ③ ✅ 성공 확인
```powershell
wsl --status
```
`기본 버전: 2` (Default Version: 2) 가 보이면 성공.

### ④ ❗ 안 되면
- "가상화를 사용하도록 설정하세요(Virtual Machine Platform)" 오류 → **BIOS에서 가상화(Intel VT-x / AMD SVM)** 를 켜야 합니다. PC 제조사마다 방법이 달라서, `노트북모델명 BIOS 가상화 켜기` 로 검색하거나 시니어에게 도움을 요청하세요.
- 이미 WSL이 설치되어 있다는 메시지 → 정상. 다음으로.

---

## 2. Docker Desktop 설치

```powershell
winget install -e --id Docker.DockerDesktop
```
- 또는 https://www.docker.com/products/docker-desktop/ 에서 **Download for Windows** 로 설치해도 됩니다.
- 설치 중 **"Use WSL 2 instead of Hyper-V"** 옵션이 보이면 ✅ 체크
- 설치 후 로그아웃/재부팅을 요구하면 따릅니다.

처음 실행:
1. 시작 메뉴 → **Docker Desktop** 실행
2. 약관 **Accept** → 로그인은 **Skip** 가능
3. 왼쪽 아래 **Engine running** (초록색) 이 될 때까지 기다리기

### ✅ 성공 확인
PowerShell을 **새로 열고**:
```powershell
docker --version
```
```powershell
docker compose version
```
```powershell
docker run --rm hello-world
```
`Hello from Docker!` 가 보이면 성공.

---

## 3. Oracle 설정 파일 만들기

```powershell
mkdir $HOME\workspace\team-oracle
```
```powershell
cd $HOME\workspace\team-oracle
```

이 매뉴얼의 [`templates/oracle-docker-compose.yml`](../templates/oracle-docker-compose.yml) 을 `docker-compose.yml` 이름으로 복사합니다.

매뉴얼 저장소를 clone 해 두었다면:
```powershell
Copy-Item $HOME\workspace\dev-onboarding-manual\templates\oracle-docker-compose.yml $HOME\workspace\team-oracle\docker-compose.yml
```
clone 하지 않았다면: VS Code로 이 폴더를 열고(`code .`) 새 파일 `docker-compose.yml` 을 만들어 템플릿 내용을 붙여넣고 저장하세요.

✅ `ls` 로 `docker-compose.yml` 이 보이면 성공.

---

## 4. Oracle 실행 (처음)

```powershell
docker compose up -d
```
처음엔 다운로드 때문에 5~15분 걸립니다.

```powershell
docker compose ps
```
`STATUS` 가 `(healthy)` 가 될 때까지 30초마다 다시 확인합니다.

접속 확인:
```powershell
docker exec -it team-oracle sqlplus appuser/appuser1234@localhost/FREEPDB1
```
`SQL>` 이 나오면 성공 🎉
```sql
SELECT user, sys_context('USERENV','CON_NAME') AS con FROM dual;
```
`APPUSER`, `FREEPDB1` 확인 후 `exit`.

---

## 5. 매일 쓰는 명령어

[02-A의 "4. 매일 쓰는 명령어"](02-A-Mac-Docker로-설치.md#4-매일-쓰는-명령어)와 **완전히 같습니다.** (폴더만 `$HOME\workspace\team-oracle`)

Windows 추가 팁:
- Docker Desktop → ⚙️ **Settings** → **General** → ✅ **Start Docker Desktop when you sign in** 을 켜 두면 PC를 켤 때 Oracle도 자동으로 켜집니다.
- Docker가 메모리를 너무 많이 쓰면: Docker Desktop을 종료하면 Oracle도 함께 꺼집니다.

---

## ❗ Windows Docker 자주 나는 문제

| 증상 | 해결 |
|---|---|
| `error during connect` / `docker daemon is not running` | Docker Desktop 앱을 실행하고 Engine running 될 때까지 기다리기 |
| `port is already allocated` | 직접 설치한 Oracle(B)이 이미 1521을 쓰는 중 → [05. 문제 해결](05-문제해결.md#포트-1521이-이미-사용-중) |
| `WSL 2 installation is incomplete` | 관리자 PowerShell에서 `wsl --update` 후 재부팅 |
| PC가 너무 느려짐 | Oracle을 안 쓸 때는 `docker compose stop` |

---

## ✅ 체크리스트
- [ ] `wsl --status` 에서 버전 2
- [ ] `docker run --rm hello-world` 성공
- [ ] `docker compose ps` 에서 `healthy`
- [ ] `sqlplus appuser/appuser1234@localhost/FREEPDB1` 접속 성공

➡️ 다음: 계정이 자동으로 만들어졌으므로 [03. 팀 계정 만들기](03-팀-계정과-스키마-만들기.md)의 **"Docker 사용자 확인"** 만 보고 [04. DBeaver](04-DBeaver-설치와-접속.md)로.
