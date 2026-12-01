# VibeSpace Production Starter

Next.js + Supabase + LiveKit backend-ready starter for the VibeSpace Myanmar/English social platform.

## Run locally
1. Install Node.js 20+.
2. Copy `.env.example` to `.env.local` and fill in Supabase project URL and anon/publishable key.
3. In Supabase SQL Editor, run `supabase/schema.sql`.
4. In Supabase Authentication settings, enable Google and Facebook OAuth and configure callback URL: `https://YOUR_DOMAIN/auth/callback` (also add localhost for development).
5. Configure an SMS provider in Supabase Auth for phone OTP.
6. Create TikTok Login Kit app and add the OAuth provider integration before enabling TikTok sign-in. This starter deliberately does not fake TikTok authentication.
7. Create LiveKit Cloud project and fill server-only API key/secret and public websocket URL.
8. Run `npm install` then `npm run dev`.

## Included
- Supabase SSR session handling and OAuth callback
- Google/Facebook OAuth and phone OTP UI
- Feed backed by Supabase Postgres
- Image/video upload to Supabase Storage with user-folder restrictions and basic MIME/size validation
- Like records, event creation and RSVP
- Authenticated LiveKit room-token endpoint
- SQL schema, RLS policies and profile-on-signup trigger

## Important before production
- Never expose `SUPABASE_SERVICE_ROLE_KEY`, OAuth client secrets, or LiveKit API secret in browser code.
- The public media bucket means uploaded post media is publicly readable. If private posts are required, change to a private bucket and issue signed URLs.
- Add full comments UI, profile editing/follow UI, moderation/report/block workflows, notifications, rate limiting, anti-spam, CAPTCHA, email verification, audit logs and backups.
- Add a TikTok OAuth provider adapter after the app credentials and redirect URI are registered; TikTok app review and permissions may apply.
- LiveKit token endpoint currently grants room publish/subscribe to authenticated users; add room ownership/role authorization before production.
- Review all RLS and storage policies with security tests. Apply database migrations to a staging project first.
- Set HTTPS, allowed redirect URLs, strong password policy, MFA policy, database backups and monitoring before launch.

This repository is source code; it does not deploy itself or create a Supabase/LiveKit account.
