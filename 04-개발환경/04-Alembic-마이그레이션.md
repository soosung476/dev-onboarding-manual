# 04-04. Alembic 마이그레이션

| 누가 읽나 | 걸리는 시간 | 끝나면 할 수 있는 것 |
|---|---|---|
| 전원 (2장은 시니어·학습용) | 30분 | 모델을 바꾸고 마이그레이션을 만들어 팀원 DB와 구조를 맞출 수 있다 |

---

## 1. 마이그레이션이 왜 필요한가요?

**문제 상황**: 내가 DBeaver로 `posts` 테이블을 만들었습니다. 내 컴퓨터에서는 잘 됩니다.
그런데 팀원이 내 코드를 받아서 실행하면 → `ORA-00942: table or view does not exist` 💥
팀원 DB에는 `posts` 테이블이 없기 때문입니다.

**해결**: 테이블 변경을 **파이썬 파일(마이그레이션)** 로 만들어서 Git으로 공유합니다.
팀원은 코드를 받은 뒤 **`uv run alembic upgrade head`** 한 줄이면 내 DB와 같은 구조가 됩니다.

```
alembic/versions/
├── 2026_10_09_1856-49f816c90568_create_users_table.py   ← 1번 변경
├── 2026_10_12_1030-a1b2c3d4e5f6_create_posts_table.py   ← 2번 변경 (1번 다음)
└── 2026_10_15_1420-f6e5d4c3b2a1_add_view_count.py       ← 3번 변경 (2번 다음)
```
→ 게임 세이브처럼 **순서대로 쌓이는 DB 변경 기록**입니다. 각 파일에는 `upgrade()`(적용)와 `downgrade()`(되돌리기)가 들어 있습니다.

Alembic은 DB 안에 `alembic_version` 이라는 작은 테이블을 만들어 **"이 DB는 몇 번까지 적용됐는지"** 를 기억합니다.

---

## 2. 처음 설정 (시니어 / 학습용)

> 팀 저장소에는 이미 설정되어 있습니다. 2장은 건너뛰고 3장으로 가도 됩니다.

`backend` 폴더에서:
```bash
uv run alembic init alembic
```
→ `alembic.ini` 와 `alembic/` 폴더가 생깁니다.

### 2-1. `alembic.ini` 수정
**파일 이름에 날짜가 붙도록** 아래 줄의 맨 앞 `# ` 을 지웁니다. (14번째 줄 근처)
```ini
file_template = %%(year)d_%%(month).2d_%%(day).2d_%%(hour).2d%%(minute).2d-%%(rev)s_%%(slug)s
```
> 💡 파일 이름이 날짜순으로 정렬되어 "언제 만든 변경인지" 바로 보입니다.

`sqlalchemy.url = driver://...` 줄은 **그대로 둡니다.** (env.py에서 `.env` 값으로 덮어씁니다. 비밀번호를 ini에 쓰면 Git에 올라가 버립니다)

### 2-2. `alembic/env.py` 수정 (3군데)

**① import 추가** — `from alembic import context` 바로 아래에:
```python
from app.core.config import settings
from app.db.base import Base
import app.models  # noqa: F401  (모든 모델을 불러와야 autogenerate 가 테이블을 찾는다)
```

**② DB 주소를 `.env` 에서 읽기** — `fileConfig(config.config_file_name)` 가 있는 `if` 블록 바로 아래에:
```python
# alembic.ini 대신 .env 의 DB 정보를 사용한다. (% 기호는 ini 문법 때문에 %% 로 바꿔줌)
config.set_main_option("sqlalchemy.url", settings.database_url.replace("%", "%%"))
```

**③ 모델 정보 연결** — `target_metadata = None` 을 찾아서:
```python
target_metadata = Base.metadata
```

수정 후 `env.py` 윗부분은 이렇게 생겼습니다:
```python
from logging.config import fileConfig

from sqlalchemy import engine_from_config
from sqlalchemy import pool

from alembic import context

from app.core.config import settings
from app.db.base import Base
import app.models  # noqa: F401  (모든 모델을 불러와야 autogenerate 가 테이블을 찾는다)

config = context.config

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

# alembic.ini 대신 .env 의 DB 정보를 사용한다. (% 기호는 ini 문법 때문에 %% 로 바꿔줌)
config.set_main_option("sqlalchemy.url", settings.database_url.replace("%", "%%"))

target_metadata = Base.metadata
```

### 2-3. 첫 마이그레이션
```bash
uv run alembic revision --autogenerate -m "create users table"
```
```bash
uv run alembic upgrade head
```
✅ `Running upgrade  -> xxxx, create users table` → DBeaver에서 `USERS`, `ALEMBIC_VERSION` 테이블 확인

---

## 3. 매일 쓰는 명령어

모두 `backend` 폴더에서 실행합니다.

| 하고 싶은 것 | 명령어 |
|---|---|
| **내 DB를 최신 구조로** | `uv run alembic upgrade head` |
| 모델 변경으로 마이그레이션 자동 생성 | `uv run alembic revision --autogenerate -m "설명"` |
| 지금 내 DB가 몇 번인지 | `uv run alembic current` |
| 전체 변경 기록 보기 | `uv run alembic history` |
| 한 단계 되돌리기 | `uv run alembic downgrade -1` |
| 최신이 여러 개인지 확인 | `uv run alembic heads` |

### 🔄 `git pull` 후 습관
```bash
git pull
```
```bash
uv sync
```
```bash
uv run alembic upgrade head
```
→ **pull 할 때마다 이 3줄을 세트로** 실행하면 "팀원 코드 받았더니 안 돼요"의 90%가 사라집니다.

---

## 4. 테이블을 바꾸는 순서 (실전)

예: `users` 테이블에 `phone` 컬럼 추가

### ① 모델 수정 — `app/models/user.py`
```python
    phone: Mapped[str | None] = mapped_column(String(20))
```
> 💡 **기존 테이블에 컬럼을 추가할 때는 `None` 허용(NULL 가능)** 으로 만드세요. 이미 데이터가 있는 테이블에 NOT NULL 컬럼을 추가하면 기존 행에 넣을 값이 없어서 오류가 납니다. (꼭 필요하면 `server_default` 를 지정)

### ② 마이그레이션 자동 생성
```bash
uv run alembic revision --autogenerate -m "add phone to users"
```
✅ `Detected added column 'users.phone'` 이 보이면 정상

### ③ 생성된 파일 **반드시 열어서 확인**
`alembic/versions/2026_..._add_phone_to_users.py`
```python
def upgrade() -> None:
    op.add_column('users', sa.Column('phone', sa.String(length=20), nullable=True))


def downgrade() -> None:
    op.drop_column('users', 'phone')
```
확인할 것:
- [ ] 내가 의도한 변경**만** 들어 있나? (다른 사람 변경이나 엉뚱한 `drop_table` 이 있으면 ❌)
- [ ] `downgrade()` 가 `upgrade()` 의 반대인가?
- [ ] 새 테이블이라면 `id` 컬럼에 `sa.Identity()` 가 있나? (없으면 Oracle에서 INSERT 할 때 `ORA-01400` 오류)

> ⚠️ **autogenerate 는 완벽하지 않습니다.** 특히 **컬럼 이름 변경**은 "삭제 + 추가"로 만들어져서 **데이터가 날아갑니다.** 이름 변경은 파일을 직접 `op.alter_column('users', 'old_name', new_column_name='new_name')` 으로 고치거나 시니어와 상의하세요.

### ④ 적용
```bash
uv run alembic upgrade head
```

### ⑤ 확인 후 커밋 (모델 + 마이그레이션 파일 함께)
```bash
git add app/models/user.py alembic/versions/
```
```bash
git commit -m "db: users 테이블에 phone 컬럼 추가 (DEV-20)"
```
> 💡 DB 변경 커밋은 타입을 **`db:`** 로 씁니다. ([커밋 규칙](../01-github/03-커밋-메시지-규칙.md))

---

## 5. 📏 팀 규칙

| # | 규칙 | 이유 |
|---|---|---|
| 1 | 테이블 변경은 **Alembic으로만** (DBeaver로 `CREATE/ALTER/DROP` 금지) | 팀원 DB와 구조가 달라짐 |
| 2 | **이미 develop에 머지된 마이그레이션 파일은 절대 수정·삭제 금지** | 팀원 DB에는 이미 적용됨. 고치려면 **새 마이그레이션**을 추가 |
| 3 | 마이그레이션 파일을 만들기 직전에 **최신 develop을 내 브랜치에 합치고 upgrade head**<br>`git switch develop` → `git pull` → `git switch 내-브랜치` → `git merge develop` → `uv run alembic upgrade head` | 남의 변경과 꼬이는 것 방지 (develop을 pull 하기만 해서는 내 브랜치에 들어오지 않음) |
| 4 | PR 하나에 마이그레이션은 **가능하면 1개** | 리뷰·되돌리기 쉬움 |
| 5 | 생성된 파일은 **반드시 눈으로 확인** | autogenerate 오작동 방지 |
| 6 | 26ai 전용 타입(VECTOR 등)·문법 사용 금지 | 21c XE 사용 팀원 DB에서 실패 ([DB 규칙](../02-database/01-먼저-읽기-구조와-규칙.md)) |
| 7 | PR 본문에 **"DB 변경 있음 — upgrade head 필요"** 표시 | 리뷰어·팀원이 놓치지 않게 |

---

## 6. ❗ 문제 해결

### "Multiple head revisions are present" — 최신이 2개
**원인**: 나와 팀원이 **같은 시점에서 각자** 마이그레이션을 만들어서 기록이 두 갈래로 나뉨
```
49f8 (users) ─┬─ a1b2 (posts, 내 것)
              └─ c3d4 (comments, 팀원 것)
```
**해결**:
```bash
uv run alembic heads
```
→ 두 개가 보이면, 두 갈래를 합치는 마이그레이션을 만듭니다:
```bash
uv run alembic merge heads -m "merge heads"
```
```bash
uv run alembic upgrade head
```
→ 생성된 merge 파일도 커밋합니다. **`develop` 에 직접 커밋하지 말고** 브랜치에서 하세요: 지금 develop 위에 있다면 `git switch -c fix/DEV-번호-merge-heads` 를 먼저 하고, `db:` 커밋 → push → PR. 잘 모르겠으면 시니어에게 요청하세요.

### "Can't locate revision identified by 'xxxx'"
**원인**: 내 DB에는 적용됐는데 그 마이그레이션 파일이 지금 코드에 없음 (다른 브랜치에서 만들었던 파일 등)
**해결**: 그 파일이 있는 브랜치로 가서 `downgrade` 하거나, 개발 DB라면 **DB 초기화**(아래) 후 다시 `upgrade head`

### "Target database is not up to date"
**원인**: 내 DB가 최신이 아닌 상태에서 `revision --autogenerate` 를 실행함
**해결**: `uv run alembic upgrade head` 먼저

### autogenerate 결과가 비어 있음 (`pass` 만 있음)
- 새 모델을 `app/models/__init__.py` 에 import 하지 않음 ← **가장 흔한 원인**
- 모델 파일을 저장하지 않음

### 마이그레이션이 중간에 실패함 (`ORA-...`)
Oracle은 테이블 변경(DDL)을 **되돌릴 수 없어서**(`Will assume non-transactional DDL`), 실패하기 전까지 실행된 부분은 이미 적용된 상태로 남습니다.
1. 오류 메시지를 읽고 마이그레이션 파일 수정 (**아직 develop에 머지 전**인 내 파일만)
2. DBeaver에서 반쯤 만들어진 테이블/컬럼을 확인
3. 개발 DB라면 가장 쉬운 방법은 **DB 초기화** ↓

### 🧹 개발 DB 초기화 (최후의 수단, 데이터 삭제됨)
- 🐳 Docker: `~/workspace/team-oracle` 에서 `docker compose down -v` → `docker compose up -d` → healthy 대기
- 🪟 직접 설치: [appuser 재생성](../02-database/03-팀-계정과-스키마-만들기.md#계정을-처음부터-다시-만들고-싶을-때-초기화)

그다음 `backend` 에서:
```bash
uv run alembic upgrade head
```

---

## ✅ 체크리스트
- [ ] `git pull → uv sync → alembic upgrade head` 3종 세트를 외웠다
- [ ] 모델 수정 → `revision --autogenerate` → **파일 확인** → `upgrade head` → 커밋 순서를 안다
- [ ] 머지된 마이그레이션 파일은 수정하지 않는다
- [ ] Multiple heads 가 뭔지 안다

➡️ 다음: [05. 프로젝트 합쳐서 실행하기](05-프로젝트-합쳐서-실행.md)
