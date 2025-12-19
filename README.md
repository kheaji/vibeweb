# AI바이브웹 (AI Vibe Web)

AI 기반 웹 개발 학습 플랫폼

## 프로젝트 소개

AI바이브웹은 AI를 활용한 웹 개발 학습을 돕는 커뮤니티 플랫폼입니다.

## 주요 기능

### 인증 시스템
- 회원가입 / 로그인
- Supabase Authentication 사용
- 세션 관리 및 보안

### 커뮤니티 게시판
- 게시글 작성, 수정, 삭제
- 게시글 목록 조회 (최신순 정렬)
- 게시글 상세 보기 및 조회수 자동 증가
- 권한별 기능 제어:
  - 로그인 사용자: 글 작성 가능
  - 작성자 본인: 자신의 글 수정/삭제 가능
  - 관리자 (@admin.com): 모든 글 삭제 가능

## 기술 스택

### Frontend
- HTML5
- CSS3
- Vanilla JavaScript (ES6+)

### Backend & Database
- [Supabase](https://supabase.com)
  - PostgreSQL Database
  - Authentication
  - Row Level Security (RLS)

## 프로젝트 구조

```
vibeweb/
├── index.html              # 메인 페이지
├── login.html              # 로그인 페이지
├── signup.html             # 회원가입 페이지
├── board.html              # 게시판 목록
├── board-write.html        # 게시글 작성
├── board-edit.html         # 게시글 수정
├── board-detail.html       # 게시글 상세
├── css/
│   └── style.css          # 스타일시트
├── js/
│   └── script.js          # 공통 JavaScript
└── README.md              # 프로젝트 문서
```

## 설치 및 실행

### 1. 프로젝트 클론

```bash
git clone [repository-url]
cd vibeweb
```

### 2. Supabase 설정

1. [Supabase](https://supabase.com)에서 새 프로젝트 생성
2. SQL Editor에서 다음 SQL 실행:

```sql
-- posts 테이블 생성
CREATE TABLE public.posts (
  id BIGSERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  author_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  author_email TEXT NOT NULL,
  views INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL,
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- RLS 활성화
ALTER TABLE public.posts ENABLE ROW LEVEL SECURITY;

-- RLS 정책 설정
CREATE POLICY "Anyone can view posts" ON public.posts FOR SELECT USING (true);
CREATE POLICY "Authenticated users can create posts" ON public.posts FOR INSERT WITH CHECK (auth.uid() = author_id);
CREATE POLICY "Authors can update own posts" ON public.posts FOR UPDATE USING (auth.uid() = author_id);
CREATE POLICY "Authors and admins can delete posts" ON public.posts FOR DELETE USING (
  auth.uid() = author_id OR
  (SELECT email FROM auth.users WHERE id = auth.uid()) LIKE '%@admin.com'
);
```

3. 프로젝트의 Supabase URL과 anon key를 각 HTML 파일에 설정:
   - `login.html`
   - `signup.html`
   - `board.html`
   - `board-write.html`
   - `board-edit.html`
   - `board-detail.html`

```javascript
const SUPABASE_URL = 'your-project-url';
const SUPABASE_ANON_KEY = 'your-anon-key';
```

### 3. 로컬 서버 실행

정적 파일이므로 간단한 HTTP 서버로 실행 가능:

#### Python 사용
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

#### Node.js 사용
```bash
npx http-server -p 8000
```

#### VS Code Live Server 사용
- VS Code에서 `index.html` 우클릭 → "Open with Live Server"

브라우저에서 `http://localhost:8000` 접속

## 보안 고려사항

⚠️ **중요**: 현재 Supabase API 키가 코드에 하드코딩되어 있습니다.
- `anon key`는 공개되어도 RLS 정책에 의해 보호됩니다
- 프로덕션 환경에서는 환경 변수 사용을 권장합니다
- RLS 정책이 올바르게 설정되어 있는지 반드시 확인하세요

## 관리자 권한

관리자 계정은 이메일이 `@admin.com`으로 끝나는 계정입니다.
- 모든 게시글 삭제 가능
- 회원가입 시 `@admin.com` 이메일로 가입하면 자동으로 관리자 권한 부여

## 라이선스

© 2024 AI바이브웹. All rights reserved.

## 개발자

AI바이브웹 개발팀

---

**프로젝트 문의**: [연락처 정보]
