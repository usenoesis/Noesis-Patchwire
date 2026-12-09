# ADR 001: Stack lock

Status: Accepted (shipped with the kit)

Patchwire uses the Noesis stack: React + TypeScript + Vite (web), Node + Express + TypeScript (API, workers), the existing shared Supabase Postgres (RLS on every table, prefix `noesis_patchwire_`), pgmq, pg_cron, Edge Functions, pgvector, nodemailer over SMTP, Vercel plus a Node container host. Custom email-OTP auth; Supabase Auth is not used. Any deviation needs a new ADR approved by the human.
