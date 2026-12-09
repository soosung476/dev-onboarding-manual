# 04-03. 백엔드 — Python + FastAPI

| 누가 읽나 | 걸리는 시간 | 끝나면 할 수 있는 것 |
|---|---|---|
| 전원 (1~3장) / 시니어·학습용 (4장 처음부터 만들기) | 1시간 30분 | 백엔드 구조를 이해하고, 실행하고, 새 API를 추가할 수 있다 |

> 📌 **이 문서의 코드는 실제 Oracle(26ai Free)에 연결해서 회원가입·로그인·토큰 확인까지 검증한 코드입니다.** (2026-10 기준: Python 3.14, FastAPI 0.143, SQLAlchemy 2.1, Alembic 1.20, python-oracledb 26, PyJWT 2.15, pwdlib 0.3)
>
> 📖 먼저: [Oracle 설치 + appuser 계정](../02-database/01-먼저-읽기-구조와-규칙.md), [uv 설치](01-공통-도구-설치.md#3-uv-python-관리-도구)

---

## 1. 우리가 쓰는 도구와 역할

| 라이브러리 | 역할 | 비유 |
|---|---|---|
| **FastAPI** | API 서버 프레임워크. `/docs` 에 API 문서를 자동으로 만들어 줌 | 식당 주방 |
| **`fastapi[standard]`** | FastAPI + 개발 서버(uvicorn) + 이메일 검사 등 기본 세트 | 주방 기본 도구 세트 |
| **SQLAlchemy** | Python 클래스로 DB 테이블을 다루는 ORM | 통역사 (Python ↔ SQL) |
| **python-oracledb** | Oracle 접속 드라이버. **Thin 모드라 Oracle Client 설치가 필요 없음** | 전화선 |
| **Alembic** | 테이블 구조 변경 이력 관리 (마이그레이션) | 리모델링 설계도 기록 |
| **pwdlib[argon2]** | 비밀번호를 argon2 방식으로 해시 | 믹서기 (되돌릴 수 없음) |
| **PyJWT** | 로그인 토큰(JWT) 만들기·검사 | 놀이공원 손목 밴드 발급기 |
| **pydantic-settings** | `.env` 파일을 읽어서 설정으로 만들기 | 설정 비서 |
| **Ruff** (개발용) | 코드 검사 + 자동 정리 | 맞춤법 검사기 |

> 💡 비밀번호 해시는 **`pwdlib[argon2]`** 를 씁니다 (`pwlib` 이 아닙니다). FastAPI 공식 문서도 pwdlib + argon2를 권장합니다. (예전 자료의 `passlib`, `bcrypt` 는 쓰지 않습니다)

---

## 2. 폴더 구조

```
backend/
├── pyproject.toml          ← 프로젝트 정보 + 설치된 라이브러리 목록 (uv가 관리)
├── uv.lock                 ← 정확한 버전 기록 (직접 수정 ❌, 커밋 ✅)
├── .python-version         ← 이 프로젝트의 Python 버전 (3.14)
├── .env.example            ← 환경 변수 양식 (커밋 ✅)
├── .env                    ← 내 DB 비밀번호 등 (커밋 ❌❌❌)
├── alembic.ini             ← Alembic 설정
├── alembic/
│   ├── env.py              ← Alembic이 우리 설정·모델을 읽도록 연결
│   └── versions/           ← 마이그레이션 파일들 (커밋 ✅)
└── app/
    ├── main.py             ← 시작점: FastAPI 앱, CORS, 라우터 등록
    ├── core/
    │   ├── config.py       ← .env 읽기
    │   └── security.py     ← 비밀번호 해시, JWT
    ├── db/
    │   ├── base.py         ← 모든 모델의 부모 클래스
    │   └── session.py      ← DB 연결, 요청마다 세션 열고 닫기
    ├── models/             ← DB 테이블 정의 (SQLAlchemy)
    │   ├── __init__.py     ← ⚠️ 모든 모델을 여기서 import
    │   └── user.py
    ├── schemas/            ← API 요청·응답 모양 정의 (Pydantic)
    │   └── user.py
    └── api/
        ├── deps.py         ← 공통 의존성 (DB 세션, 현재 로그인 사용자)
        └── routes/         ← API 엔드포인트
            ├── health.py
            └── auth.py
```

### models 와 schemas 는 뭐가 다른가요?

| | `models/` (SQLAlchemy) | `schemas/` (Pydantic) |
|---|---|---|
| 무엇 | **DB 테이블**의 모양 | **API로 주고받는 JSON**의 모양 |
| 예 | `User` (id, email, **password_hash**, …) | `UserResponse` (id, email, nickname) |
| 왜 따로? | DB에는 비밀번호 해시가 있지만, **API 응답에는 절대 내보내면 안 되기 때문** | |

### 요청 하나가 처리되는 흐름
```
프론트 POST /auth/login {"email", "password"}
  → main.py (CORS 통과)
  → api/routes/auth.py 의 login()
      ├─ schemas/user.py LoginRequest 로 입력 검사 (이메일 형식 등)
      ├─ api/deps.py → db/session.py 로 DB 세션 받기
      ├─ models/user.py User 로 DB 조회
      ├─ core/security.py 로 비밀번호 확인 + 토큰 생성
  ← schemas/user.py TokenResponse 모양으로 응답
```

---

## 3. 실행하기 (팀 저장소를 받은 후)

```bash
cd ~/workspace/저장소이름/backend
```

### 처음 한 번

**① 라이브러리 설치**
```bash
uv sync
```
→ `.venv` 폴더(가상환경)를 만들고 `uv.lock` 에 적힌 버전 그대로 설치합니다. Python 3.14가 없으면 자동으로 받습니다.

**② `.env` 만들기**
🍎 Mac
```bash
cp .env.example .env
```
🪟 Windows
```powershell
Copy-Item .env.example .env
```
VS Code로 `.env` 를 열어서 **내 DB에 맞게** 수정합니다:
```env
DB_USER=appuser
DB_PASSWORD=appuser1234
DB_HOST=localhost
DB_PORT=1521
DB_SERVICE=FREEPDB1        # ← 21c XE 사용자는 XEPDB1

JWT_SECRET_KEY=아래-명령으로-만든-긴-문자열
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

FRONTEND_ORIGIN=http://localhost:5173
```

`JWT_SECRET_KEY` 는 토큰 위조를 막는 비밀 열쇠입니다. 아래 명령으로 랜덤 문자열을 만들어 붙여넣으세요:
```bash
uv run python -c "import secrets; print(secrets.token_urlsafe(32))"
```

**③ DB 테이블 만들기**
```bash
uv run alembic upgrade head
```
✅ `Running upgrade  -> xxxx, create users table` 같은 줄이 나오면 성공. (이미 최신이면 `Running upgrade` 줄 없이 `INFO ... Context impl OracleImpl.` 같은 줄만 나와도 정상)

### 매번 — 서버 실행
```bash
uv run fastapi dev app/main.py
```
✅ 성공 확인:
```
 🌐 Server started at http://127.0.0.1:8000
    Documentation at http://127.0.0.1:8000/docs
...
INFO:     Application startup complete.
```

브라우저에서:
- http://localhost:8000/health → `{"status":"ok","db":"connected"}` 가 보이면 **DB 연결까지 성공** 🎉
- http://localhost:8000/docs → **API 문서 + 테스트 화면** (Swagger UI)

`dev` 모드는 코드를 저장하면 서버가 자동으로 재시작됩니다. 끌 때는 `Ctrl + C`.

### /docs 에서 API 직접 테스트하기
1. http://localhost:8000/docs 접속
2. `POST /auth/signup` 클릭 → **Try it out** → 요청 본문 수정:
   ```json
   {"email": "test@example.com", "password": "password123", "nickname": "테스터"}
   ```
   → **Execute** → 응답 `201` 확인
3. `POST /auth/login` 으로 같은 이메일/비밀번호 → 응답의 `access_token` 값 복사
4. 화면 오른쪽 위 🔓 **Authorize** → 토큰 붙여넣기 → Authorize
5. `GET /auth/me` → Execute → 내 정보가 나오면 로그인 흐름 전체 성공 🎉
6. DBeaver에서 `SELECT * FROM users;` → `password_hash` 가 `$argon2id$...` 로 저장된 것 확인 (비밀번호 원문은 어디에도 없음)

### 명령어 모음
| 명령어 | 하는 일 | 언제 |
|---|---|---|
| `uv sync` | 라이브러리 설치/동기화 | 처음 / **`git pull` 후 pyproject.toml·uv.lock이 바뀌었을 때** |
| `uv run fastapi dev app/main.py` | 개발 서버 실행 | 개발할 때 |
| `uv run alembic upgrade head` | DB를 최신 구조로 | 처음 / **`git pull` 후 `alembic/versions` 가 바뀌었을 때** |
| `uv run ruff check .` | 코드 검사 | **PR 전** |
| `uv run ruff format .` | 코드 모양 정리 | **PR 전** (저장 시 자동이면 생략) |
| `uv add 패키지이름` | 라이브러리 추가 | 시니어 승인 후 |
| `uv add --dev 패키지이름` | 개발용 라이브러리 추가 (pytest 등) | 시니어 승인 후 |

> 💡 **`uv run`** 을 앞에 붙이면 이 프로젝트의 가상환경(.venv)에서 실행됩니다. 가상환경을 직접 활성화(`activate`)할 필요가 없습니다.
> VS Code에서 Python 인터프리터를 고르라고 하면 `backend/.venv` 를 선택하세요. (`⌘/Ctrl + Shift + P` → `Python: Select Interpreter`)

---

## 4. 처음부터 만들기 (시니어 / 학습용)

### 4-1. 프로젝트 생성 + 라이브러리 설치
```bash
uv init backend --app --no-package --vcs none --python 3.14
```
```bash
cd backend
```
```bash
uv add "fastapi[standard]" sqlalchemy oracledb alembic pyjwt "pwdlib[argon2]" pydantic-settings
```
```bash
uv add --dev ruff
```
uv가 만든 예제 파일 `main.py` 는 삭제합니다.

> 💡 옵션 설명: `--app` 앱용 프로젝트, `--no-package` 라이브러리로 배포하지 않음(단순 구조), `--vcs none` 팀 저장소 안에 Git을 또 만들지 않음

`pyproject.toml` 맨 아래에 Ruff 설정 추가 (프론트 Prettier와 같은 줄 길이 100):
```toml
[tool.ruff]
line-length = 100
```

폴더 만들기:

🍎 Mac
```bash
mkdir -p app/core app/db app/models app/schemas app/api/routes
```
```bash
touch app/__init__.py app/core/__init__.py app/db/__init__.py app/schemas/__init__.py app/api/__init__.py app/api/routes/__init__.py
```
🪟 Windows
```powershell
mkdir app/core, app/db, app/models, app/schemas, app/api/routes
```
```powershell
New-Item app/__init__.py, app/core/__init__.py, app/db/__init__.py, app/schemas/__init__.py, app/api/__init__.py, app/api/routes/__init__.py
```
> `__init__.py` 는 "이 폴더는 Python 패키지입니다"라는 표시입니다. 빈 파일이면 됩니다.

### 4-2. 환경 변수 — `.env.example`
```env
# ── DB 접속 정보 (각자 자기 PC에 맞게 .env 에서 수정) ──
DB_USER=appuser
DB_PASSWORD=appuser1234
DB_HOST=localhost
DB_PORT=1521
# 26ai Free: FREEPDB1 / 21c XE: XEPDB1
DB_SERVICE=FREEPDB1

# ── JWT 설정 ──
# uv run python -c "import secrets; print(secrets.token_urlsafe(32))" 로 생성 (32자 이상, 운영 서버는 반드시 다른 값)
JWT_SECRET_KEY=change-me
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

# ── 프론트엔드 주소 (CORS 허용) ──
FRONTEND_ORIGIN=http://localhost:5173
```
그리고 내 PC용 `.env` 로 복사한 뒤 (🍎 `cp .env.example .env` / 🪟 `Copy-Item .env.example .env`), `JWT_SECRET_KEY` 를 위 명령으로 만든 값으로 바꿉니다. **`.env` 가 없으면 4-11의 `alembic` 이 `Field required` 오류로 멈춥니다.**

### 4-3. 설정 — `app/core/config.py`
```python
from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    """`.env` 파일의 값을 읽어서 담아두는 설정 상자."""

    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")

    DB_USER: str
    DB_PASSWORD: str
    DB_HOST: str = "localhost"
    DB_PORT: int = 1521
    DB_SERVICE: str = "FREEPDB1"

    # 32자 미만(예: change-me)이면 서버가 켜지지 않게 막는다 → 약한 키로 토큰이 위조되는 사고 방지
    JWT_SECRET_KEY: str = Field(min_length=32)
    JWT_ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 60

    FRONTEND_ORIGIN: str = "http://localhost:5173"

    @property
    def database_url(self) -> str:
        # oracle+oracledb://계정:비밀번호@호스트:포트/?service_name=서비스이름
        return (
            f"oracle+oracledb://{self.DB_USER}:{self.DB_PASSWORD}"
            f"@{self.DB_HOST}:{self.DB_PORT}/?service_name={self.DB_SERVICE}"
        )


settings = Settings()
```
> 💡 접속 주소의 `?service_name=` 부분이 **Service Name 방식** 접속입니다. ([DB 팀 규칙](../02-database/01-먼저-읽기-구조와-규칙.md) 참고)

### 4-4. DB 연결 — `app/db/base.py`, `app/db/session.py`
```python
# app/db/base.py
from sqlalchemy.orm import DeclarativeBase


class Base(DeclarativeBase):
    """모든 테이블(모델) 클래스가 상속받는 부모 클래스."""
```
```python
# app/db/session.py
from collections.abc import Generator

from sqlalchemy import create_engine
from sqlalchemy.orm import Session, sessionmaker

from app.core.config import settings

engine = create_engine(settings.database_url, pool_pre_ping=True)
SessionLocal = sessionmaker(bind=engine, autoflush=False)


def get_db() -> Generator[Session]:
    """API 요청 하나마다 DB 세션을 열고, 끝나면 반드시 닫는다."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### 4-5. 모델 — `app/models/user.py`, `app/models/__init__.py`
```python
# app/models/user.py
from datetime import datetime

from sqlalchemy import DateTime, Identity, String, func
from sqlalchemy.orm import Mapped, mapped_column

from app.db.base import Base


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(Identity(), primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    password_hash: Mapped[str] = mapped_column(String(255))
    nickname: Mapped[str] = mapped_column(String(50))
    created_at: Mapped[datetime] = mapped_column(DateTime, server_default=func.current_timestamp())
```
```python
# app/models/__init__.py
# Alembic 이 모든 모델을 찾을 수 있도록 여기서 한 번씩 import 한다.
# 새 모델 파일을 만들면 반드시 여기에 한 줄 추가!
from app.models.user import User  # noqa: F401
```
> 💡 Oracle 주의점
> - `id` 는 **`Identity()`** 로 자동 증가 번호를 만듭니다. (Oracle 12c 이상 지원, 21c·26ai 모두 OK)
> - 문자열은 **반드시 길이를 지정** (`String(255)`). 길이 없는 `String` 은 `alembic upgrade` 때 `ORA-00906: missing left parenthesis` 오류가 납니다. 긴 글은 `Text`.
> - `Mapped[str | None]` 처럼 `None` 을 허용하면 NULL 가능 컬럼이 됩니다.

### 4-6. 스키마 — `app/schemas/user.py`
```python
from pydantic import BaseModel, ConfigDict, EmailStr, Field


class SignupRequest(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8)
    nickname: str = Field(min_length=1, max_length=50)


class LoginRequest(BaseModel):
    email: EmailStr
    password: str


class UserResponse(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    email: EmailStr
    nickname: str


class TokenResponse(BaseModel):
    access_token: str
    token_type: str = "bearer"
```
> `UserResponse` 에는 `password_hash` 가 **없습니다.** 응답 모델에 없는 필드는 자동으로 빠지므로 비밀번호 해시가 새어 나가지 않습니다.

### 4-7. 보안 — `app/core/security.py`
```python
from datetime import UTC, datetime, timedelta

import jwt
from pwdlib import PasswordHash

from app.core.config import settings

# argon2 알고리즘으로 비밀번호를 해시(복구 불가능한 암호문)로 바꾼다.
password_hash = PasswordHash.recommended()


def hash_password(plain_password: str) -> str:
    return password_hash.hash(plain_password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    return password_hash.verify(plain_password, hashed_password)


def create_access_token(subject: str) -> str:
    expire = datetime.now(UTC) + timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES)
    payload = {"sub": subject, "exp": expire}
    return jwt.encode(payload, settings.JWT_SECRET_KEY, algorithm=settings.JWT_ALGORITHM)


def decode_access_token(token: str) -> str | None:
    """토큰이 올바르면 subject(사용자 id)를, 아니면 None 을 돌려준다."""
    try:
        payload = jwt.decode(token, settings.JWT_SECRET_KEY, algorithms=[settings.JWT_ALGORITHM])
    except jwt.InvalidTokenError:
        return None
    return payload.get("sub")
```
> 📏 **팀 규칙: 비밀번호는 항상 `hash_password()` 로 저장하고 `verify_password()` 로 비교합니다.** 평문 저장·직접 비교(`==`)는 코드 리뷰에서 `[필수]` 반려 대상입니다.

### 4-8. 공통 의존성 — `app/api/deps.py`
```python
from typing import Annotated

from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from sqlalchemy.orm import Session

from app.core.security import decode_access_token
from app.db.session import get_db
from app.models.user import User

DbSession = Annotated[Session, Depends(get_db)]
bearer_scheme = HTTPBearer()


def get_current_user(
    db: DbSession,
    credentials: Annotated[HTTPAuthorizationCredentials, Depends(bearer_scheme)],
) -> User:
    user_id = decode_access_token(credentials.credentials)
    user = db.get(User, int(user_id)) if user_id else None
    if user is None:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="로그인이 필요합니다.")
    return user


CurrentUser = Annotated[User, Depends(get_current_user)]
```
> 💡 API 함수의 매개변수에 `db: DbSession` 을 쓰면 DB 세션이, `current_user: CurrentUser` 를 쓰면 **로그인한 사용자**가 자동으로 들어옵니다. 로그인이 필요한 API는 `CurrentUser` 만 추가하면 끝!

### 4-9. API — `app/api/routes/health.py`, `app/api/routes/auth.py`
```python
# app/api/routes/health.py
from fastapi import APIRouter
from fastapi.responses import JSONResponse
from sqlalchemy import text
from sqlalchemy.exc import SQLAlchemyError

from app.api.deps import DbSession

router = APIRouter(tags=["health"])


@router.get("/health")
def health(db: DbSession):
    """서버와 DB가 살아있는지 확인하는 API."""
    try:
        db.execute(text("SELECT 1 FROM dual"))
    except SQLAlchemyError:
        # 500 대신 503 + JSON 으로 응답해야 프론트에서 "DB 문제"라고 구분할 수 있다
        return JSONResponse(status_code=503, content={"status": "error", "db": "disconnected"})
    return {"status": "ok", "db": "connected"}
```
```python
# app/api/routes/auth.py
from fastapi import APIRouter, HTTPException, status
from sqlalchemy import select

from app.api.deps import CurrentUser, DbSession
from app.core.security import create_access_token, hash_password, verify_password
from app.models.user import User
from app.schemas.user import LoginRequest, SignupRequest, TokenResponse, UserResponse

router = APIRouter(prefix="/auth", tags=["auth"])


@router.post("/signup", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
def signup(body: SignupRequest, db: DbSession):
    if db.scalar(select(User).where(User.email == body.email)):
        raise HTTPException(status_code=400, detail="이미 가입된 이메일입니다.")
    user = User(
        email=body.email,
        password_hash=hash_password(body.password),
        nickname=body.nickname,
    )
    db.add(user)
    db.commit()
    db.refresh(user)
    return user


@router.post("/login", response_model=TokenResponse)
def login(body: LoginRequest, db: DbSession):
    user = db.scalar(select(User).where(User.email == body.email))
    if user is None or not verify_password(body.password, user.password_hash):
        raise HTTPException(status_code=401, detail="이메일 또는 비밀번호가 올바르지 않습니다.")
    return TokenResponse(access_token=create_access_token(str(user.id)))


@router.get("/me", response_model=UserResponse)
def me(current_user: CurrentUser):
    return current_user
```

### 4-10. 시작점 — `app/main.py`
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.api.routes import auth, health
from app.core.config import settings

app = FastAPI(title="우리 서비스 API")

# 프론트엔드(5173 포트)에서 오는 요청을 허락한다.
app.add_middleware(
    CORSMiddleware,
    allow_origins=[settings.FRONTEND_ORIGIN],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(health.router)
app.include_router(auth.router)
```

### 4-11. Alembic 설정
→ [04. Alembic 마이그레이션 — 처음 설정](04-Alembic-마이그레이션.md#2-처음-설정-시니어--학습용) 을 따라 한 뒤:
```bash
uv run alembic revision --autogenerate -m "create users table"
```
```bash
uv run alembic upgrade head
```
```bash
uv run fastapi dev app/main.py
```
→ [3장의 /docs 테스트](#docs-에서-api-직접-테스트하기)로 확인. 끝!

---

## 5. 새 API 추가하는 순서 (실전)

예: "게시글(posts) CRUD" 를 만든다면

| 순서 | 파일 | 할 일 |
|---|---|---|
| 1 | `app/models/post.py` | `Post` 모델 작성 |
| 2 | `app/models/__init__.py` | `from app.models.post import Post  # noqa: F401` **추가 (잊으면 Alembic이 못 찾음)** |
| 3 | 터미널 | `uv run alembic revision --autogenerate -m "create posts table"` → 생성된 파일 **눈으로 확인** → `uv run alembic upgrade head` |
| 4 | `app/schemas/post.py` | `PostCreate`, `PostResponse` 등 |
| 5 | `app/api/routes/posts.py` | `router = APIRouter(prefix="/posts", tags=["posts"])` + 엔드포인트 |
| 6 | `app/main.py` | `app.include_router(posts.router)` |
| 7 | `/docs` | 직접 테스트 |
| 8 | 노션 | 기술 문서에 API 명세 추가, 프론트 담당자에게 멘션 |

### API 설계 규칙
| 하고 싶은 것 | 메서드 + 주소 | 성공 코드 |
|---|---|---|
| 목록 조회 | `GET /posts` | 200 |
| 하나 조회 | `GET /posts/{post_id}` | 200 (없으면 404) |
| 생성 | `POST /posts` | 201 |
| 수정 | `PATCH /posts/{post_id}` | 200 |
| 삭제 | `DELETE /posts/{post_id}` | 204 |

- 주소는 **영어 소문자 복수형 명사**: `/posts`, `/order-items` (동사 ❌: `/getPosts`)
- JSON 필드 이름은 **snake_case**: `created_at`, `user_id`
- 에러 메시지(`detail`)는 **사용자에게 보여 줄 수 있는 한국어 문장**으로

---

## ❗ 자주 나는 문제

| 증상 | 원인 / 해결 |
|---|---|
| `pydantic_core... Field required ... DB_USER` | `.env` 파일이 없음 / `backend` 폴더가 아닌 곳에서 실행함 → `cd backend` 후 실행 |
| `JWT_SECRET_KEY ... String should have at least 32 characters` | `.env` 의 `JWT_SECRET_KEY` 가 `change-me` 그대로임 → [처음 한 번](#처음-한-번)의 명령으로 만든 값으로 교체 |
| `DPY-6005: cannot connect to database` + `DPY-6001: Service "..." is not registered with the listener (Similar to ORA-12514)` | `.env` 의 `DB_SERVICE` 확인 (`FREEPDB1` / `XEPDB1`) → [DB 문제 해결](../02-database/05-문제해결.md) |
| `DPY-6005` + `Connection refused` | Oracle이 꺼져 있음 / `DB_PORT` 확인 |
| `ORA-01017: invalid credential or not authorized` | `.env` 의 `DB_USER` / `DB_PASSWORD` 확인 |
| `ORA-00942: table or view does not exist` | `uv run alembic upgrade head` 를 안 함 |
| `ModuleNotFoundError: No module named 'app'` | `backend` 폴더에서 실행해야 함 |
| `ModuleNotFoundError: No module named 'fastapi'` | `uv sync` 안 함 / `uv run` 을 안 붙임 |
| `Address already in use` (8000) | 이미 켜진 서버가 있음. 다른 터미널 탭 확인 |
| 프론트에서 CORS 오류 | `.env` 의 `FRONTEND_ORIGIN` 이 `http://localhost:5173` 인지 (끝에 `/` 없이) |
| 응답이 `422 Unprocessable Content` | 요청 JSON 모양이 스키마와 다름. 응답의 `detail` 에 어느 필드가 문제인지 나옴 |

> 💡 **오류가 나면 터미널의 `Traceback` 맨 아래 줄부터** 읽으세요. 마지막 줄이 진짜 원인이고, 그 위의 `File "app/..."` 줄이 내 코드의 어느 위치인지 알려 줍니다.

---

## ✅ 체크리스트
- [ ] models(DB) 와 schemas(API) 의 차이를 안다
- [ ] `uv sync` → `.env` → `alembic upgrade head` → `fastapi dev` 로 실행했다
- [ ] `/health` 에서 `"db":"connected"` 를 확인했다
- [ ] `/docs` 에서 회원가입 → 로그인 → Authorize → `/auth/me` 를 해 봤다
- [ ] 새 모델은 `models/__init__.py` 에 등록해야 한다는 것을 안다

➡️ 다음: [04. Alembic 마이그레이션](04-Alembic-마이그레이션.md)
