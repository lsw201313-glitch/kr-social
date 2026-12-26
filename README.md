# KR — Connect with your world

KR is a Next.js starter for the social platform concept. This first codebase is a working UI foundation, not yet a public social network.

## Run locally
1. Install Node.js 20+.
2. Run `npm install`.
3. Copy `.env.example` to `.env.local`.
4. Run `npm run dev`.

## Before real launch
Connect Supabase Auth and database, implement server-side authorization and row-level security, storage limits, reporting/blocking, moderation, privacy controls, and test them. Do not put service-role keys in browser code. Never commit `.env.local`.

## Deploy
Import this repository into Vercel after the app builds successfully. Add Supabase environment variables in Vercel settings only after configuring Supabase.
