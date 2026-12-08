# talentfolio

## 🚀 다운받아서 실행하기

이 저장소에는 API 키·비밀번호가 들어있지 않습니다. 받은 뒤 아래 순서로 본인 값을 발급해서 넣으세요.

### 0. 준비물
- Node.js 20.6 이상, npm
- [Supabase](https://supabase.com) 프로젝트 (DB 스키마는 [jd-fit-analyzer](https://github.com/sung1842/jd-fit-analyzer) 의 `docs/architecture/sql/` 참고)
- Gemini API 키 (분석 기능용)
- (선택) jd-fit-analyzer orchestrator 를 로컬에서 실행 (`http://localhost:3002`)

### 1. 받기 & 설치

```bash
git clone https://github.com/sung1842/test1.git
cd test1/talentfolio
npm install
```

### 2. 환경변수 (.env.local)

```bash
cp .env.example .env.local
```

| 변수 | 필수 | 발급처 / 설명 |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | ✅ | Supabase → Project Settings → API → Project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | ✅ | 같은 화면의 anon(publishable) 키. 브라우저에 노출되므로 RLS 로 보호 |
| `SUPABASE_SERVICE_ROLE_KEY` | ✅ | 같은 화면의 service_role 키. **서버 전용 비밀키**, 절대 공개 금지 |
| `GEMINI_API_KEY` | ✅ | [Google AI Studio](https://aistudio.google.com/apikey) |
| `NEXT_PUBLIC_SITE_URL` | | 사이트 주소 (기본 `http://localhost:3000`) |
| `NEXT_PUBLIC_JD_ANALYZER_URL` | | jd-fit-analyzer 주소 (기본 `http://localhost:3002`) |
| `NEXT_PUBLIC_SHOW_DEMO` | | 데모 표시 여부 (선택) |
| `SEED_PASSWORD` | 시드 시 | 테스트 계정 공통 비밀번호 (직접 정하세요) |

### 3. 실행

```bash
npm run dev      # http://localhost:3000
```

테스트 후보자 데이터를 넣고 싶다면:

```bash
node --env-file=.env.local scripts/seed-profiles.mjs
```

### 문제 해결
- 로그인/데이터가 안 보이면 `.env.local` 의 Supabase URL·키가 맞는지, 환경변수를 바꾼 뒤 `npm run dev` 를 재시작했는지 확인하세요.

---

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
