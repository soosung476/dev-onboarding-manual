# 04. 개발 환경 — React + FastAPI

> ⏱️ 2~3시간 · 👤 전원 · 02·03 문서의 **4장(처음부터 만들기)** 은 시니어·학습용이라 건너뛰어도 됩니다.

| 순서 | 문서 | 끝나면 할 수 있는 것 | 시간 |
|---|---|---|---|
| 1 | [공통 도구 설치](01-공통-도구-설치.md) | VS Code · Node.js · uv(Python) 설치 완료 | 40분 |
| 2 | [프론트엔드 — React + Vite](02-프론트엔드-React-Vite.md) | 프론트를 실행하고 새 화면·API 호출을 추가한다 | 1시간 |
| 3 | [백엔드 — FastAPI](03-백엔드-FastAPI.md) | 백엔드를 실행하고 새 API를 추가한다 | 1시간 30분 |
| 4 | [Alembic 마이그레이션](04-Alembic-마이그레이션.md) | 모델을 바꾸고 팀원 DB 구조를 맞춘다 | 30분 |
| 5 | [프로젝트 합쳐서 실행하기](05-프로젝트-합쳐서-실행.md) | DB + 백엔드 + 프론트를 켜고 로그인까지 동작시킨다 | 30분 |
| 6 | [Claude로 개발하기](06-Claude로-개발하기.md) | Claude Code를 안전하게 써서 PR까지 올린다 (**입문자 필수**) | 30분 |

## 📌 실행 순서 한눈에

```
① DB      Oracle 켜져 있는지 확인     docker ps → team-oracle (healthy)   / Windows 직접 설치는 자동 실행
② 백엔드   cd backend    uv sync → .env 만들기 → uv run alembic upgrade head → uv run fastapi dev app/main.py
                         ✅ http://localhost:8000/health → {"status":"ok","db":"connected"}
③ 프론트   cd frontend   npm install → .env 만들기 → npm run dev
                         ✅ http://localhost:5173 → "백엔드 연결 성공 ✅"
```

자세한 단계는 [05. 프로젝트 합쳐서 실행하기](05-프로젝트-합쳐서-실행.md#3-처음-실행-clone-직후-한-번)를 보세요.

➡️ 다 끝났다면: [README의 Day 3 체크리스트](../README.md#day-3--첫-기여)로 첫 PR에 도전! · 🏠 [전체 목차](../README.md)
