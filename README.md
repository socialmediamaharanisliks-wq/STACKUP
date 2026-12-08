# StackUp

StackUp makes budgeting feel a little more like progress and a little less like homework. This project is being built in small feature checkpoints. The current checkpoint includes the responsive app shell, email/Google auth wiring, and the four-step onboarding flow.

## Run locally

1. Install Node.js 20.19+ or 22.12+.
2. Install dependencies with `npm install`.
3. Copy `.env.example` to `.env.local` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` from your Supabase project.
4. In Supabase, enable **Google** under **Auth → Providers** and enter a Google OAuth Web client ID and client secret. A Supabase project key by itself does not enable Google sign-in.
5. In Google Cloud, add `http://127.0.0.1:5173` as an authorized JavaScript origin and add the callback URL shown on the Supabase Google provider page as an authorized redirect URI. In Supabase **Auth → URL Configuration**, allow `http://127.0.0.1:5173` as a redirect URL.
6. Apply the SQL migrations in `supabase/migrations` to your Supabase project in filename order. If you already applied `0001_onboarding_core.sql`, also apply the newer goal-options migration.
7. Start the app with `npm run dev`. Restart Vite whenever `.env.local` changes.

If the database migration is not installed yet, onboarding still works and keeps the starter plan in the current browser tab. That local plan is not synced to Supabase until the migration has been applied.

Google sign-in requires the Supabase project settings and Google provider setup described above.

## Build and deploy

- Create a production build with `npm run build`.
- Preview a build locally with `npm run preview`.
- For Vercel or Netlify, set the two `VITE_SUPABASE_*` environment variables and use `npm run build` with `dist` as the output folder.

The browser only uses a Supabase publishable key. Keep `.env.local` local; never put a Supabase secret or service role key in a `VITE_` variable. Google’s OAuth client secret belongs in Supabase Auth provider settings, not in this app.
