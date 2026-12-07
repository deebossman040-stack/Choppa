# BAKI — App Discovery & Publishing

A responsive marketplace starter for discovering Android, iPhone and web apps. The public catalogue is open to everyone; publishing is restricted to an administrator account.

## Included
- Responsive public app catalogue with search, category and platform filters
- Admin sign-in and publishing form
- Supabase database and Row Level Security policies
- Admin-only app-file upload bucket
- Demo listings shown until a Supabase project is connected

## Run locally
1. Install Node.js 20 or later.
2. In this folder run `npm install`.
3. Copy `.env.example` to `.env.local` and add your Supabase project URL and anon key.
4. Run the SQL in `supabase/schema.sql` in the Supabase SQL Editor.
5. Start the site with `npm run dev` and open http://localhost:3000.

## Set up the administrator
1. In Supabase Authentication, create the administrator user (email and password).
2. Copy that user's UUID from the Auth users page.
3. Replace `USER_UUID` in the final SQL snippet in `supabase/schema.sql` and run it.
4. Sign in at `/admin`.

Only users with a matching `profiles.role = 'admin'` row can publish or upload files. Do not put a Supabase service-role key in browser code.

## Important production work before launch
- App binaries are stored in a public-download bucket so published app links can be downloaded by visitors; only administrators can upload through the configured RLS policy. Do not upload private or confidential files.
- Add app review, malware scanning, file-type/size validation, copyright and content policies, reporting, and takedown processes.
- For iPhone apps, link to an official App Store listing or distribute through Apple's approved channels. A website cannot replace Apple's app distribution and signing requirements.
- Add privacy policy, terms, support contact, monitoring, backups and a production hosting provider (e.g. Vercel).
- The included sample app cards are demonstration content, not real downloadable apps.

## Deploy
Push this project to a Git provider, import it into Vercel, add the two `NEXT_PUBLIC_SUPABASE_*` environment variables, and deploy. Connect a custom domain after testing.
