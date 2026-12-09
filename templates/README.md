# templates — 복사해서 쓰는 파일 모음

| 파일 | 어디에 두나 | 설명 | 관련 문서 |
|---|---|---|---|
| `.gitignore` | 팀 저장소 루트 | `.env`, `node_modules`, `.venv` 등 커밋 제외 | [사고 대처](../01-github/05-충돌과-사고-대처.md) |
| `.gitattributes` | 팀 저장소 루트 | 줄바꿈을 LF로 통일 (Mac/Windows 혼용) | |
| `.editorconfig` | 팀 저장소 루트 | 들여쓰기·인코딩 규칙 | |
| `.vscode/settings.json` | 팀 저장소 루트 `.vscode/` | 저장 시 자동 포맷 (Prettier / Ruff) | [공통 도구](../04-개발환경/01-공통-도구-설치.md) |
| `.vscode/extensions.json` | 팀 저장소 루트 `.vscode/` | 추천 확장 목록 | [공통 도구](../04-개발환경/01-공통-도구-설치.md) |
| `.github/pull_request_template.md` | 팀 저장소 `.github/` | PR 본문 양식 | [브랜치·PR](../01-github/04-브랜치-전략과-PR.md) |
| `.github/ISSUE_TEMPLATE/*.md` | 팀 저장소 `.github/ISSUE_TEMPLATE/` | 이슈 양식 | |
| `CLAUDE.md.example` | 팀 저장소 루트에 **`CLAUDE.md`** 로 | Claude에게 주는 팀 규칙 | [Claude로 개발하기](../04-개발환경/06-Claude로-개발하기.md) |
| `.claude/settings.json` | 팀 저장소 루트 `.claude/` | Claude Code가 `.env` 를 읽거나 고치지 못하게 차단 (커밋해서 팀 전체에 적용) | [Claude로 개발하기](../04-개발환경/06-Claude로-개발하기.md#6--안전-규칙-반드시-지키기) |
| `backend.env.example` | `backend/.env.example` | 백엔드 환경 변수 양식 | [백엔드](../04-개발환경/03-백엔드-FastAPI.md) |
| `frontend.env.example` | `frontend/.env.example` | 프론트 환경 변수 양식 | [프론트엔드](../04-개발환경/02-프론트엔드-React-Vite.md) |
| `.gitmessage` | **각자 홈 폴더** `~/.gitmessage` | 커밋 메시지 템플릿 | [커밋 규칙](../01-github/03-커밋-메시지-규칙.md) |
| `oracle-docker-compose.yml` | **각자** `~/workspace/team-oracle/docker-compose.yml` | Docker용 Oracle 26ai Free | [Mac Docker](../02-database/02-A-Mac-Docker로-설치.md) / [Windows Docker](../02-database/02-C-Windows-Docker로-설치.md) |

> 💡 `.` 으로 시작하는 파일은 Mac Finder / Windows 탐색기에서 **숨김 파일**이라 안 보일 수 있습니다.
> - 🍎 Finder: `⌘ + Shift + .` 으로 숨김 파일 보기
> - 🪟 탐색기: `보기` → `표시` → `숨긴 항목` 체크
> - VS Code에서는 항상 보입니다.

> 📄 이 폴더의 파일은 [MIT 라이선스](LICENSE)입니다. 팀 저장소에 자유롭게 복사·수정해서 쓰세요.
