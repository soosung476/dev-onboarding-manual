# 04-02. 프론트엔드 — React + Vite

| 누가 읽나 | 걸리는 시간 | 끝나면 할 수 있는 것 |
|---|---|---|
| 전원 (1~3장) / 시니어·학습용 (4장 처음부터 만들기) | 1시간 | 프론트엔드 폴더 구조를 이해하고, 실행하고, 새 화면과 API 호출을 추가할 수 있다 |

> 📌 **이 문서의 코드는 실제로 설치·빌드해서 검증한 코드입니다.** (2026-10 기준: Vite 8, React 19, Tailwind 4, react-router-dom 7, Redux Toolkit 2, axios 1)

---

## 1. 우리가 쓰는 도구와 역할

| 라이브러리 | 역할 | 비유 |
|---|---|---|
| **React** | 화면을 컴포넌트(레고 블록)로 만드는 라이브러리 | 레고 |
| **Vite** | 개발 서버 실행 + 배포용 빌드 도구. 저장하면 화면이 즉시 바뀜 | 작업대 |
| **Tailwind CSS** | `className="text-xl font-bold"` 처럼 클래스로 디자인 | 미리 만든 스티커 |
| **react-router-dom** | 주소(`/login`, `/posts/3`)에 따라 다른 화면 보여 주기 | 건물 층별 안내 |
| **axios** | 백엔드 API 호출 | 주문 전화 |
| **Redux Toolkit + react-redux** | 여러 화면이 함께 쓰는 값(로그인 정보 등) 보관 | 공용 게시판 |

### 추가 라이브러리 (필요할 때 시니어와 상의 후 설치)

| 라이브러리 | 용도 | 설치 |
|---|---|---|
| react-hook-form + zod + @hookform/resolvers | 입력 폼 관리 + 입력값 검사 | `npm install react-hook-form zod @hookform/resolvers` |
| react-hot-toast | "저장되었습니다" 같은 알림 팝업 | `npm install react-hot-toast` |
| dayjs | 날짜 계산·표시 (`2026-10-09` → `3일 전`) | `npm install dayjs` |
| lucide-react | 아이콘 | `npm install lucide-react` |
| clsx + tailwind-merge | 조건에 따라 className 합치기 | `npm install clsx tailwind-merge` |

> ⚠️ **라이브러리는 마음대로 추가하지 마세요.** 비슷한 일을 하는 라이브러리가 여러 개 들어오면 프로젝트가 복잡해집니다. 필요하면 PR 본문에 "왜 필요한지"를 적고 시니어 승인을 받습니다.

> 💡 `react-router-dom` 에 대해: 2026년에 `react-router` v8이 나왔지만, 우리 팀은 **`react-router-dom` v7** 을 씁니다. v7은 지금도 정식 지원(latest) 버전입니다. 인터넷 예제를 볼 때는 **v7 기준**인지 확인하세요. (공식 문서 https://reactrouter.com 에서 버전 선택 가능, 우리는 `createBrowserRouter` 를 쓰는 **Data 모드**)

---

## 2. 폴더 구조

```
frontend/
├── index.html              ← 웹페이지의 뼈대 (거의 안 건드림)
├── package.json            ← 설치된 라이브러리 목록 + 실행 명령어
├── package-lock.json       ← 정확한 버전 기록 (직접 수정 ❌, 커밋 ✅)
├── vite.config.js          ← Vite 설정 (Tailwind 플러그인 등)
├── .env.example            ← 환경 변수 양식 (커밋 ✅)
├── .env                    ← 내 환경 변수 (커밋 ❌)
├── .prettierrc             ← 코드 정리 규칙
├── .oxlintrc.json          ← 코드 검사(oxlint) 규칙 (Vite가 자동으로 만듦)
├── public/                 ← 그대로 제공되는 파일 (favicon 등)
└── src/
    ├── main.jsx            ← 시작점: Redux + Router 연결
    ├── router.jsx          ← 주소 ↔ 화면 연결표
    ├── index.css           ← Tailwind 불러오기
    ├── api/
    │   └── client.js       ← axios 설정 (토큰 자동 첨부, 401 처리)
    ├── store/
    │   ├── index.js        ← Redux 저장소
    │   └── authSlice.js    ← 로그인 상태
    ├── layouts/
    │   └── RootLayout.jsx  ← 모든 화면 공통 틀 (헤더 등)
    ├── pages/              ← 주소 하나 = 페이지 하나
    │   ├── HomePage.jsx
    │   ├── LoginPage.jsx
    │   └── NotFoundPage.jsx
    ├── components/         ← 여러 페이지에서 재사용하는 조각 (버튼, 카드…)
    └── assets/             ← 이미지 등
```

### 파일 이름 규칙
| 종류 | 규칙 | 예 |
|---|---|---|
| 컴포넌트·페이지 | **PascalCase** + `.jsx` | `LoginPage.jsx`, `PostCard.jsx` |
| 그 외 JS | **camelCase** + `.js` | `client.js`, `authSlice.js` |
| 페이지 이름 | `무엇Page` | `PostListPage.jsx` |

---

## 3. 실행하기 (팀 저장소를 받은 후)

```bash
cd ~/workspace/저장소이름/frontend
```

### 처음 한 번
```bash
npm install
```
→ `package.json` 에 적힌 라이브러리를 `node_modules` 폴더에 설치합니다. (1~3분)

환경 변수 파일 만들기:
🍎 Mac
```bash
cp .env.example .env
```
🪟 Windows
```powershell
Copy-Item .env.example .env
```
`.env` 내용 (보통 그대로 두면 됩니다):
```env
VITE_API_URL=http://localhost:8000
```
> 💡 Vite에서는 **`VITE_` 로 시작하는 변수만** 코드에서 `import.meta.env.VITE_API_URL` 로 읽을 수 있습니다.
> ⚠️ 프론트엔드 `.env` 값은 **브라우저에 그대로 노출**됩니다. 비밀번호나 비밀 키는 절대 넣지 마세요.

### 매번
```bash
npm run dev
```
✅ 성공 확인:
```
  VITE v8.x.x  ready in 300 ms
  ➜  Local:   http://localhost:5173/
```
브라우저에서 http://localhost:5173 접속 → 화면이 보이면 성공. 끌 때는 터미널에서 `Ctrl + C`.

### 명령어 모음
| 명령어 | 하는 일 | 언제 |
|---|---|---|
| `npm install` | 라이브러리 설치 | 처음 / **`git pull` 후 package.json이 바뀌었을 때** |
| `npm run dev` | 개발 서버 실행 | 개발할 때 |
| `npm run build` | 배포용 빌드 (`dist/` 생성) | **PR 올리기 전 오류 확인** |
| `npm run lint` | 코드 검사 (oxlint) | **PR 올리기 전** |
| `npx prettier --write src` | 코드 모양 일괄 정리 | 저장 시 자동 정리가 안 될 때 |
| `npm install 패키지이름` | 라이브러리 추가 | 시니어 승인 후 |

> ⚠️ `npm install` 중 `npm warn allow-scripts ... fsevents` 같은 **경고(warn)** 와 `npm notice New major version of npm available` 같은 **알림(notice)** 은 무시해도 됩니다. **npm을 마음대로 업그레이드하지 마세요.** **`npm error` / `ERR!`** 만 문제입니다.

---

## 4. 처음부터 만들기 (시니어 / 학습용)

> 팀 저장소에는 이미 만들어져 있습니다. 연습하고 싶다면 `~/workspace/practice` 같은 별도 폴더에서 해 보세요.

### 4-1. 프로젝트 생성
```bash
npm create vite@latest frontend -- --template react --no-interactive
```
```bash
cd frontend
```
```bash
npm install
```
> 💡 `--template react` = JavaScript + React 템플릿. (TypeScript를 쓰려면 `react-ts`. 우리 팀은 JavaScript)

### 4-2. 라이브러리 설치
```bash
npm install tailwindcss @tailwindcss/vite react-router-dom axios @reduxjs/toolkit react-redux
```
```bash
npm install -D prettier prettier-plugin-tailwindcss
```
불필요한 기본 파일 삭제: `src/App.jsx`, `src/App.css`

### 4-3. Tailwind 설정

`vite.config.js` 전체를 아래로 교체:
```js
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
  server: {
    port: 5173,
    // 5173이 사용 중이면 5174로 몰래 바꾸지 말고 오류를 낸다 (백엔드 CORS 설정이 5173 기준)
    strictPort: true,
  },
})
```

`src/index.css` 전체를 아래 **한 줄**로 교체:
```css
@import 'tailwindcss';
```
> 💡 Tailwind v4부터는 `tailwind.config.js` 파일이 **필요 없습니다.** 인터넷의 옛날 글(v3)에 나오는 `npx tailwindcss init`, `@tailwind base;` 는 쓰지 마세요.

`.prettierrc` (프로젝트 폴더에 새로 만들기):
```json
{
  "semi": false,
  "singleQuote": true,
  "printWidth": 100,
  "plugins": ["prettier-plugin-tailwindcss"]
}
```
> `prettier-plugin-tailwindcss` 는 Tailwind 클래스 순서를 자동으로 정렬해 줍니다. → 팀원끼리 순서 때문에 충돌이 안 남

### 4-4. 환경 변수
`.env.example` (커밋함):
```env
# 백엔드 API 주소
VITE_API_URL=http://localhost:8000
```
그리고 내 PC용 `.env` 로 복사합니다 (`.env` 는 커밋하지 않음). **이걸 빼먹으면 API 주소가 비어서 로그인이 계속 실패합니다.**
🍎 Mac
```bash
cp .env.example .env
```
🪟 Windows
```powershell
Copy-Item .env.example .env
```

### 4-5. axios 클라이언트 — `src/api/client.js`
```js
import axios from 'axios'

// 모든 API 요청은 이 client 를 통해서 보낸다.
const client = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10000,
})

// 요청 보내기 직전: 로그인 토큰이 있으면 헤더에 붙인다.
client.interceptors.request.use((config) => {
  const token = localStorage.getItem('accessToken')
  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})

// 응답 받은 직후: 401(로그인 만료)이면 토큰을 지우고 로그인 화면으로 보낸다.
// 단, 로그인 요청 자체의 401(비밀번호 틀림)은 화면에서 에러 문구로 보여 줘야 하므로 제외한다.
client.interceptors.response.use(
  (response) => response,
  (error) => {
    const isLoginRequest = error.config?.url === '/auth/login'
    if (error.response?.status === 401 && !isLoginRequest) {
      localStorage.removeItem('accessToken')
      window.location.href = '/login'
    }
    return Promise.reject(error)
  },
)

export default client
```

> 📏 **팀 규칙: 컴포넌트에서 `axios` 를 직접 import 하지 말고 항상 `client` 를 씁니다.** 그래야 토큰 첨부·에러 처리가 한 곳에서 관리됩니다.

### 4-6. Redux — `src/store/authSlice.js`
```js
import { createSlice } from '@reduxjs/toolkit'

const initialState = {
  user: null,
  isLoggedIn: Boolean(localStorage.getItem('accessToken')),
}

const authSlice = createSlice({
  name: 'auth',
  initialState,
  reducers: {
    loginSuccess(state, action) {
      state.user = action.payload.user
      state.isLoggedIn = true
      localStorage.setItem('accessToken', action.payload.accessToken)
    },
    logout(state) {
      state.user = null
      state.isLoggedIn = false
      localStorage.removeItem('accessToken')
    },
  },
})

export const { loginSuccess, logout } = authSlice.actions
export default authSlice.reducer
```

`src/store/index.js`
```js
import { configureStore } from '@reduxjs/toolkit'
import authReducer from './authSlice'

export const store = configureStore({
  reducer: {
    auth: authReducer,
  },
})
```

> 💡 **Redux에는 "여러 화면이 같이 쓰는 값"만** 넣습니다. (로그인 정보, 장바구니 등)
> 한 화면에서만 쓰는 값(입력창 내용 등)은 그 컴포넌트의 `useState` 로 충분합니다.

### 4-7. 라우터 — `src/router.jsx`
```jsx
import { createBrowserRouter } from 'react-router-dom'
import RootLayout from './layouts/RootLayout'
import HomePage from './pages/HomePage'
import LoginPage from './pages/LoginPage'
import NotFoundPage from './pages/NotFoundPage'

export const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    children: [
      { index: true, element: <HomePage /> },
      { path: 'login', element: <LoginPage /> },
      { path: '*', element: <NotFoundPage /> },
    ],
  },
])
```

### 4-8. 시작점 — `src/main.jsx`
```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { Provider } from 'react-redux'
import { RouterProvider } from 'react-router-dom'
import { store } from './store'
import { router } from './router'
import './index.css'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <Provider store={store}>
      <RouterProvider router={router} />
    </Provider>
  </StrictMode>,
)
```

### 4-9. 공통 틀 — `src/layouts/RootLayout.jsx`
```jsx
import { Link, Outlet } from 'react-router-dom'
import { useDispatch, useSelector } from 'react-redux'
import { logout } from '../store/authSlice'

export default function RootLayout() {
  const isLoggedIn = useSelector((state) => state.auth.isLoggedIn)
  const dispatch = useDispatch()

  return (
    <div className="min-h-screen bg-gray-50">
      <header className="flex items-center gap-4 bg-white px-6 py-4 shadow">
        <Link to="/" className="text-lg font-bold">
          우리 서비스
        </Link>
        <nav className="ml-auto flex gap-3">
          {isLoggedIn ? (
            <button onClick={() => dispatch(logout())} className="text-sm text-gray-600">
              로그아웃
            </button>
          ) : (
            <Link to="/login" className="text-sm text-blue-600">
              로그인
            </Link>
          )}
        </nav>
      </header>
      <main className="mx-auto max-w-3xl p-6">
        <Outlet />
      </main>
    </div>
  )
}
```
> `<Outlet />` 자리에 주소에 맞는 페이지(Home, Login …)가 들어갑니다.

### 4-10. 페이지들

`src/pages/HomePage.jsx` — 백엔드 연결 확인용
```jsx
import { useEffect, useState } from 'react'
import client from '../api/client'

export default function HomePage() {
  const [status, setStatus] = useState('확인 중...')

  useEffect(() => {
    client
      .get('/health')
      .then((res) =>
        // db 값까지 확인: .env 가 없으면 Vite가 HTML을 200으로 돌려줘서 "가짜 성공"이 될 수 있음
        setStatus(
          res.data?.db === 'connected'
            ? '백엔드 연결 성공 ✅ (DB: connected)'
            : '백엔드 연결 실패 ❌ — frontend/.env 의 VITE_API_URL 을 확인하세요',
        ),
      )
      .catch((err) =>
        setStatus(
          err.response?.data?.db === 'disconnected'
            ? '백엔드는 켜졌지만 DB 연결 실패 ❌ — Oracle이 켜져 있나요?'
            : '백엔드 연결 실패 ❌ — 백엔드 서버가 켜져 있나요?',
        ),
      )
  }, [])

  return (
    <section className="rounded-xl bg-white p-6 shadow">
      <h1 className="mb-2 text-2xl font-bold">홈</h1>
      <p className="text-gray-700">{status}</p>
    </section>
  )
}
```

`src/pages/LoginPage.jsx`
```jsx
import { useState } from 'react'
import { useDispatch } from 'react-redux'
import { useNavigate } from 'react-router-dom'
import client from '../api/client'
import { loginSuccess } from '../store/authSlice'

export default function LoginPage() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [error, setError] = useState('')
  const dispatch = useDispatch()
  const navigate = useNavigate()

  async function handleSubmit(e) {
    e.preventDefault()
    setError('')
    try {
      const res = await client.post('/auth/login', { email, password })
      dispatch(loginSuccess({ user: { email }, accessToken: res.data.access_token }))
      navigate('/')
    } catch {
      setError('이메일 또는 비밀번호가 올바르지 않습니다.')
    }
  }

  return (
    <form onSubmit={handleSubmit} className="space-y-3 rounded-xl bg-white p-6 shadow">
      <h1 className="text-2xl font-bold">로그인</h1>
      <input
        className="w-full rounded border p-2"
        placeholder="이메일"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <input
        className="w-full rounded border p-2"
        type="password"
        placeholder="비밀번호"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />
      {error && <p className="text-sm text-red-600">{error}</p>}
      <button className="w-full rounded bg-blue-600 p-2 font-semibold text-white">로그인</button>
    </form>
  )
}
```

`src/pages/NotFoundPage.jsx`
```jsx
export default function NotFoundPage() {
  return <p className="text-center text-gray-500">페이지를 찾을 수 없습니다 (404)</p>
}
```

### 4-11. 확인
```bash
npm run build
```
```bash
npm run lint
```
✅ `✓ built in ...` 이 나오고 lint 오류가 없으면 완성.

---

## 5. 새 화면 추가하는 순서 (실전)

예: "게시글 목록 페이지 `/posts`" 를 만든다면

1. **페이지 파일 생성**: `src/pages/PostListPage.jsx`
2. **라우터에 등록**: `src/router.jsx` 맨 위에 import 를 추가하고, `children` 에 추가
   ```jsx
   import PostListPage from './pages/PostListPage'
   ```
   ```jsx
   { path: 'posts', element: <PostListPage /> },
   ```
   > ⚠️ import 를 빼먹어도 `npm run build` 는 통과하지만, 그 화면에 들어가면 **흰 화면**(`ReferenceError`)이 됩니다.
3. **API 호출**: 컴포넌트 안에서 `client.get('/posts')` (백엔드 담당자와 API 모양을 먼저 맞추기 — 노션 API 명세 참고)
4. **링크 추가**: 헤더 등에 `<Link to="/posts">게시글</Link>`
   > ⚠️ 페이지 이동에 `<a href>` 를 쓰면 화면 전체가 새로고침되어 Redux 상태가 날아갑니다. **항상 `<Link>` 또는 `useNavigate()`** 를 쓰세요.
5. `npm run build`, `npm run lint` 로 확인 → 커밋

### 주소에 번호가 들어가는 페이지 (`/posts/3`)
```jsx
// router.jsx
{ path: 'posts/:postId', element: <PostDetailPage /> },
```
```jsx
// PostDetailPage.jsx
import { useParams } from 'react-router-dom'

export default function PostDetailPage() {
  const { postId } = useParams() // "3"
  // client.get(`/posts/${postId}`) ...
}
```

---

## 6. Tailwind 빠른 참고

| 하고 싶은 것 | 클래스 |
|---|---|
| 글자 크기 | `text-sm` `text-base` `text-lg` `text-xl` `text-2xl` |
| 글자 굵기 | `font-normal` `font-semibold` `font-bold` |
| 글자 색 / 배경색 | `text-gray-700` `bg-blue-600` (숫자 50~950, 클수록 진함) |
| 여백 (안쪽 / 바깥) | `p-4` `px-6` `py-2` / `m-4` `mt-2` `mb-4` (1 = 0.25rem = 4px) |
| 가로 배치 | `flex items-center gap-4` |
| 세로 간격 | `space-y-3` |
| 모서리 둥글게 / 그림자 | `rounded` `rounded-xl` / `shadow` |
| 가운데 정렬 + 최대 너비 | `mx-auto max-w-3xl` |
| 반응형 (화면 넓을 때만) | `md:flex` `lg:text-xl` |
| 마우스 올렸을 때 | `hover:bg-blue-700` |

공식 문서: https://tailwindcss.com/docs (검색창에 하고 싶은 것을 영어로 검색, 예: `font size`)

---

## ❗ 자주 나는 문제

| 증상 | 원인 / 해결 |
|---|---|
| `'vite' is not recognized` / `vite: command not found` | `npm install` 을 안 함 |
| 화면에 "백엔드 연결 실패" | 백엔드 서버가 꺼져 있음 / `.env` 의 `VITE_API_URL` 확인 / `.env` 수정 후 `npm run dev` **재시작** 필요 |
| 브라우저 콘솔(F12)에 `CORS policy` 오류 | 백엔드 `.env` 의 `FRONTEND_ORIGIN` 이 `http://localhost:5173` 인지 확인 |
| Tailwind 클래스가 적용 안 됨 | `index.css` 에 `@import 'tailwindcss';` 가 있는지, `vite.config.js` 에 `tailwindcss()` 가 있는지 |
| `Port 5173 is in use` / `Found another Vite dev process` | 이미 켜 둔 개발 서버가 있음. 다른 터미널 탭 확인 후 `Ctrl + C` |
| 브라우저 콘솔에 CORS 오류 + 백엔드 터미널에 빨간 `Traceback` | CORS 문제가 아니라 **백엔드 500 오류**입니다 (오류 응답에는 CORS 헤더가 안 붙음). 백엔드 터미널의 오류부터 확인 |
| 새로고침하면 로그아웃됨 | `authSlice` 의 `initialState` 가 localStorage를 읽는지 확인 |
| `git pull` 후 실행이 안 됨 | 다른 사람이 라이브러리를 추가함 → `npm install` |

> 💡 브라우저 **개발자 도구(F12 / 🍎 `⌥ + ⌘ + I`)** 의 **Console** 탭(오류), **Network** 탭(API 요청·응답)을 보는 습관을 들이세요. 대부분의 원인이 여기 보입니다.

---

## ✅ 체크리스트
- [ ] 각 라이브러리의 역할을 설명할 수 있다
- [ ] `npm install` → `.env` 만들기 → `npm run dev` 로 실행했다
- [ ] axios는 `client` 를 통해서만 쓴다
- [ ] 페이지 이동은 `<Link>` / `useNavigate()`
- [ ] PR 전에 `npm run build`, `npm run lint`

➡️ 다음: [03. 백엔드 — FastAPI](03-백엔드-FastAPI.md)
