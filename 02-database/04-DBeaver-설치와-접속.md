# 02-04. DBeaver 설치와 접속

| 누가 읽나 | 걸리는 시간 | 끝나면 할 수 있는 것 |
|---|---|---|
| 전원 | 20분 | DBeaver로 내 Oracle에 접속해서 SQL을 실행하고 테이블을 볼 수 있다 |

> **DBeaver** = DB를 **엑셀처럼 눈으로 보고**, SQL을 실행하는 무료 프로그램입니다.

---

## 1. 설치

### 🍎 Mac
```bash
brew install --cask dbeaver-community
```

### 🪟 Windows
```powershell
winget install -e --id DBeaver.DBeaver.Community
```

또는 https://dbeaver.io/download/ 에서 **Community Edition** 을 받아 설치해도 됩니다. (Enterprise/Ultimate/PRO 는 유료 버전이니 받지 마세요)

### ✅ 성공 확인
DBeaver를 실행합니다.
- 처음 실행 시 "샘플 데이터베이스를 만들까요?" → **아니오(No)**
- 업데이트 알림이 뜨면 나중에 해도 됩니다.

> 💡 메뉴를 한국어로 바꾸고 싶다면: `Window` → `Preferences` (🍎 Mac은 `DBeaver` → `Settings`, `⌘ + ,`) → `User Interface` → `Regional settings` → Language: `한국어` → 재시작. **이 문서는 영어 메뉴 기준**이고, 괄호 안에 한국어를 같이 적었습니다.

---

## 2. Oracle 접속 만들기

### ② 따라 하기
1. 왼쪽 위 **🔌+ 아이콘 (New Database Connection / 새 데이터베이스 연결)** 클릭
   - 또는 메뉴 `Database` → `New Database Connection`
2. 목록에서 **Oracle** 선택 → **Next**
3. **Main** 탭을 아래 표대로 채웁니다:

| 칸 | 입력값 (26ai Free) | 입력값 (21c XE) |
|---|---|---|
| Connection type | `Basic` | `Basic` |
| Host | `localhost` | `localhost` |
| Port | `1521` | `1521` |
| Database | `FREEPDB1` | `XEPDB1` |
| Database 옆 드롭다운 | ⚠️ **`Service Name`** (SID 아님!) | ⚠️ **`Service Name`** |
| Authentication | `Oracle Database Native` | `Oracle Database Native` |
| Username | `appuser` | `appuser` |
| Role | `Normal` | `Normal` |
| Password | `appuser1234` | `appuser1234` |
| Save password | ✅ 체크 | ✅ 체크 |

```
┌ Main ─────────────────────────────────────────────────┐
│ Connection type: [Basic ▼]                             │
│ Host: [localhost        ]  Port: [1521]                │
│ Database: [FREEPDB1     ]  [Service Name ▼]  ← 여기!   │
│ Authentication: [Oracle Database Native ▼]             │
│ Username: [appuser   ]  Role: [Normal ▼]               │
│ Password: [••••••••••]  ☑ Save password                │
└────────────────────────────────────────────────────────┘
```

4. 왼쪽 아래 **Test Connection (연결 테스트)** 클릭
5. 처음이면 **"Driver files are missing — Download driver files"** 창이 뜹니다 → **Download** 클릭 (Oracle 접속용 부품을 받는 것, 1번만)
6. ✅ **`Connected`** 창이 뜨면 성공! → **OK**
7. **Finish (완료)**

### 이름 바꾸기 (추천)
왼쪽 **Database Navigator** 에 생긴 접속을 마우스 오른쪽 → **Rename** → `team-oracle (appuser)`

### ④ ❗ 안 되면
| 메시지 | 원인 | 해결 |
|---|---|---|
| `ORA-12514: listener does not currently know of service` | Service Name 오타 / DB 아직 켜지는 중 | `FREEPDB1` / `XEPDB1` 철자 확인, 1~2분 후 재시도 |
| `ORA-12505: listener does not currently know of SID` | 드롭다운이 **SID** 로 되어 있음 | **Service Name** 으로 변경 |
| `ORA-12541: no listener` / `Connection refused` / `IO Error: The Network Adapter could not establish the connection` | Oracle이 꺼져 있음 | Docker: `~/workspace/team-oracle` 에서 `docker compose up -d`, 직접 설치: 서비스 시작 |
| `ORA-01017: invalid username/password` | 계정·비밀번호 오타 또는 계정 없음 | [03. 팀 계정 만들기](03-팀-계정과-스키마-만들기.md) 다시 확인 |
| 드라이버 다운로드 실패 | 회사/카페 네트워크 차단 | 다른 네트워크(휴대폰 핫스팟)에서 다시 시도 |

더 많은 오류: [05. 문제 해결](05-문제해결.md)

---

## 3. SQL 실행해 보기

1. 접속 이름을 클릭하고 상단 **SQL 버튼** (또는 `Ctrl + ]`, 🍎 `⌘ + ]`) → **SQL Editor** 가 열립니다.
2. 아래를 입력합니다:
```sql
SELECT user, sys_context('USERENV','CON_NAME') AS con, sysdate FROM dual;
```
3. 커서를 그 줄에 두고 **`Ctrl + Enter`** (🍎 `⌘ + Enter`)
4. ✅ 아래 결과 창에 `APPUSER | FREEPDB1 | 오늘 날짜` 가 나오면 성공 🎉 (Docker는 UTC 기준이라 오전 9시 전에는 어제 날짜로 보여도 정상)

### 실행 단축키

| 하고 싶은 것 | 🪟 Windows | 🍎 Mac |
|---|---|---|
| 커서가 있는 SQL 한 문장 실행 | `Ctrl + Enter` | `⌘ + Enter` |
| 파일 전체(여러 문장) 실행 | `Alt + X` | `⌥ + X` |
| SQL 예쁘게 정렬 | `Ctrl + Shift + F` | `⌘ + Shift + F` |
| 자동 완성 | `Ctrl + Space` | `Ctrl + Space` |
| 주석 처리 | `Ctrl + /` | `⌘ + /` |

> 💡 여러 SQL을 한 파일에 쓸 때는 **문장 끝에 `;`** 를 붙이고, **문장 사이에 빈 줄**을 두세요. DBeaver가 문장을 구분하기 쉬워집니다.

---

## 4. 테이블 보기

백엔드에서 `uv run alembic upgrade head` 를 실행한 뒤라면 테이블이 생겨 있습니다.

1. 왼쪽 **Database Navigator** → `team-oracle (appuser)` → **Schemas** → **APPUSER** → **Tables** 펼치기
2. 테이블 이름 더블클릭
   - **Properties** 탭: 컬럼 목록, 타입
   - **Data** 탭: 저장된 데이터 (엑셀처럼 보임)
   - **ER Diagram** 탭: 테이블 관계도
3. 새 테이블이 안 보이면: 접속 이름 클릭 후 **`F5` (새로고침)**

> 💡 Schemas 아래에 `SYS`, `SYSTEM` 등 다른 스키마가 많이 보여서 헷갈리면:
> 접속 마우스 오른쪽 → **Edit Connection** → 왼쪽 **Connection settings → Initialization / General(버전에 따라 다름)** 에서 기본 스키마를 `APPUSER` 로 지정하거나,
> Navigator 상단 🔽 필터에서 `APPUSER` 만 보이게 설정할 수 있습니다.

---

## 5. ⚠️ 반드시 알아야 할 것 — 커밋(Commit)과 트랜잭션

DBeaver 상단 툴바에 **`Auto`** 또는 **`Manual`** (또는 `Txn`) 표시가 있습니다.

| 모드 | 의미 |
|---|---|
| **Auto (자동 커밋)** | `INSERT`/`UPDATE`/`DELETE` 실행 즉시 DB에 확정 저장 |
| **Manual (수동 커밋)** | 실행해도 **임시 상태**. `COMMIT` 을 해야 확정, `ROLLBACK` 하면 취소 |

**자주 생기는 일**: Manual 모드에서 DBeaver로 데이터를 넣고 `COMMIT` 을 안 함 → 백엔드 API에서는 데이터가 **안 보임** → "왜 안 되지?" 😵
→ DBeaver에서 데이터를 바꿨다면 **`COMMIT;` 을 실행**하거나, 툴바의 **Commit** 버튼을 누르세요.

> ⚠️ Manual 모드에서 커밋하지 않은 채로 두면 그 행이 **잠겨서(lock)** 백엔드 API가 멈춘 것처럼 보일 수 있습니다. 작업이 끝나면 꼭 Commit 또는 Rollback 하세요.

---

## 6. DBeaver 사용 규칙 (팀 규칙 복습)

| ✅ DBeaver로 해도 되는 것 | ❌ DBeaver로 하지 않는 것 |
|---|---|
| 데이터 조회 (`SELECT`) | 테이블 생성·수정·삭제 (`CREATE/ALTER/DROP TABLE`) → **Alembic으로** |
| 테스트 데이터 넣기·고치기 (커밋 잊지 말기) | 다른 사람 DB에 접속해서 작업 |
| SQL 연습, 쿼리 성능 확인 | `system` 계정으로 일상 작업 |

---

## ✅ 체크리스트
- [ ] DBeaver Community 설치
- [ ] `appuser` 접속 만들기, Database 드롭다운은 **Service Name**
- [ ] `SELECT user ... FROM dual` 결과로 `APPUSER` 확인
- [ ] Auto/Manual 커밋 차이를 안다

➡️ 다음: 문제가 있으면 [05. 문제 해결](05-문제해결.md), 없으면 [03-notion / 01. 노션 처음 시작하기](../03-notion/01-노션-처음-시작하기.md)
