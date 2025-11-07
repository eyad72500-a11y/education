# Smart Education (starter)

This is a minimal Next.js (app dir) starter for the Smart Education project.

## Setup

1. Install dependencies:
```
npm install
```

2. Set environment variables (in Vercel or local `.env.local`):
```
NEXT_PUBLIC_SUPABASE_URL=https://ymprxvysnaduvmhwbycg.supabase.co
NEXT_PUBLIC_SUPABASE_ANON=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InltcHJ4dnlzbmFkdXZtaHdieWNnIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjI1NDIwNTEsImV4cCI6MjA3ODExODA1MX0.UUolQLsOCkYy4sPiYlnwDD4RGPl3dLUgAreK2xcOVos
```

3. Create the `submissions` table in Supabase (SQL editor):
```sql
create table public.submissions (
  id bigserial primary key,
  student_name text,
  score integer,
  percentage double precision,
  wrong_questions text,
  created_at timestamptz default now()
);
```

4. Run locally:
```
npm run dev
```

Student page: `/student`
Teacher page: `/teacher`
