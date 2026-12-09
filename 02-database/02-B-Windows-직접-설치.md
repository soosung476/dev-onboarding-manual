# 02-B. Windows — Oracle 직접 설치

| 누가 읽나 | 걸리는 시간 | 끝나면 할 수 있는 것 |
|---|---|---|
| Docker를 쓰지 않는 Windows 사용자 | 40분 (다운로드 포함) | 내 PC에 Oracle 26ai Free가 설치되고 켜진다 |

> 📖 먼저 읽기: [01. 먼저 읽기 — 구조와 규칙](01-먼저-읽기-구조와-규칙.md)
> 이미 **Oracle 21c XE** 가 설치되어 있고 잘 된다면 이 문서는 건너뛰고 [03. 팀 계정 만들기](03-팀-계정과-스키마-만들기.md)로 가세요.
>
> ⚠️ 이 문서의 화면 순서는 Oracle 공식 설치 안내를 기준으로 작성했습니다. 버전에 따라 버튼 이름이 조금 다를 수 있습니다. 다르면 이 문서를 고쳐 주세요(PR 환영).

---

## 0. 설치 전 확인 (중요!)

| 확인 | 방법 | 문제가 있으면 |
|---|---|---|
| Windows 10/11 **64비트** | `설정` → `시스템` → `정보` → "시스템 종류" | 32비트는 설치 불가 |
| Windows **Pro / Enterprise / Education** 에디션 | `설정` → `시스템` → `정보` → "에디션" | **Home** 은 Oracle 공식 지원 대상이 아님 → [C. Docker 설치](02-C-Windows-Docker로-설치.md) 사용 |
| 디스크 여유 공간 10GB 이상 | 파일 탐색기 → 내 PC | 공간 확보 |
| **Windows 사용자 이름이 한글이 아님** | PowerShell에서 `echo $env:USERNAME` | 한글이면 설치 오류가 잘 납니다 → 아래 설치 경로를 꼭 `C:\oracle` 로 지정. 그래도 실패하면 [C. Docker 설치](02-C-Windows-Docker로-설치.md) 사용 |
| 관리자 권한 계정 | 설치 시 "관리자 권한으로 실행" 가능해야 함 | IT 담당자에게 요청 |
| 다른 Oracle이 설치되어 있지 않음 | `제어판` → `프로그램 제거` 에서 Oracle 검색 | 기존 것을 쓰거나 제거 후 설치 |

---

## 1. 설치 파일 다운로드

1. 브라우저에서 **https://www.oracle.com/database/free/get-started/** 접속
2. **Windows** 항목의 다운로드 링크 클릭
   - 파일 이름 예: `oracle-ai-database-free-26ai-23.26.x.windows.x64.zip` (약 1.4GB)
3. Oracle 계정 로그인을 요구하면 무료 가입 후 로그인
4. 다운로드한 zip 파일을 **마우스 오른쪽 → 모두 압축 풀기** → 위치는 `C:\oracle-setup` 처럼 **영어로만 된 짧은 경로**에 풀기

---

## 2. 설치 프로그램 실행

1. 압축을 푼 폴더 안의 **`setup.exe`** 를 **마우스 오른쪽 → 관리자 권한으로 실행**
2. 설치 마법사가 열리면 **다음(Next)**
3. 라이선스 동의 → **다음**
4. **설치 위치(Destination Folder)**: `C:\oracle\` 처럼 **한글·띄어쓰기 없는 경로**로 지정 → **다음**
5. **데이터베이스 비밀번호 입력** — `SYS`, `SYSTEM`, `PDBADMIN` 관리자 계정의 비밀번호입니다.
   - 팀 통일값: **`oracle`** 을 입력 (내 PC 개발용이므로 간단하게)
   - ⚠️ 만약 너무 짧다고 거부되면 `Oracle1234` 처럼 정하고, **어딘가에 적어 두세요.**
6. **설치(Install)** → 10~30분 기다립니다.
7. 완료 화면에 접속 정보가 표시됩니다. **사진을 찍거나 메모**하세요. 이런 내용입니다:
   ```
   Multitenant container database: localhost:1521
   Pluggable database: localhost:1521/FREEPDB1
   ```
   → **`FREEPDB1`** 이 우리가 쓸 Service Name입니다.
8. **마침(Finish)**

> 💡 Windows 방화벽 알림이 뜨면 **취소(허용 안 함)** 를 누르세요. 내 PC 안(localhost)에서만 접속하므로 허용할 필요가 없고, 허용하면 같은 네트워크의 다른 사람이 접속을 시도할 수 있습니다.

---

## 3. ✅ 성공 확인

**PowerShell을 새로 열고**:
```powershell
sqlplus system/oracle@localhost:1521/FREEPDB1
```
(5번에서 비밀번호를 다르게 정했다면 `oracle` 대신 그 비밀번호)

```
Connected to:
Oracle AI Database 26ai Free ...
SQL>
```
`SQL>` 이 나오면 성공 🎉 (한국어 Windows에서는 `다음에 접속됨:` 처럼 한국어로 나올 수 있습니다)
```sql
SELECT sys_context('USERENV','CON_NAME') AS con FROM dual;
```
`FREEPDB1` 이 나오면 완벽합니다.
```sql
exit
```

### ❗ 안 되면
| 증상 | 해결 |
|---|---|
| `'sqlplus' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램 이름으로 인식되지 않습니다` | PowerShell을 **완전히 닫고 다시 열기**. 그래도 안 되면 PC 재부팅 |
| `ORA-12541: TNS:no listener` | Oracle 서비스가 꺼져 있음 → 아래 "4. 켜고 끄기" 확인 |
| `ORA-12514` | DB가 아직 켜지는 중일 수 있음. 2~3분 후 다시. 계속되면 [05. 문제 해결](05-문제해결.md) |
| `ORA-01017` | 비밀번호 오타. 설치 때 입력한 비밀번호 확인 |

---

## 4. 켜고 끄기

직접 설치한 Oracle은 **Windows 서비스**로 등록되어 **PC를 켜면 자동으로 켜집니다.** 따로 할 일은 없습니다.

PC가 느려서 끄고 싶다면:
1. `⊞ Windows` 키 → `서비스` 검색 → 실행
2. 이름이 `OracleServiceFREE` 와 `OracleOraDB...TNSListener` 인 항목
3. 마우스 오른쪽 → **중지** / **시작**
4. 자동으로 안 켜지게 하려면: 더블클릭 → 시작 유형 **수동**

> ⚠️ 두 서비스(DB 본체 + 리스너)가 **모두 실행 중**이어야 접속됩니다.

---

## ✅ 체크리스트
- [ ] `sqlplus system/비밀번호@localhost:1521/FREEPDB1` 로 접속된다
- [ ] 내 Service Name은 `FREEPDB1` 이다
- [ ] 관리자(system) 비밀번호를 기억한다

➡️ 다음: [03. 팀 계정과 스키마 만들기](03-팀-계정과-스키마-만들기.md)
