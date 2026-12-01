# ASTRA Student Council Dashboard

Next.js + Supabase. Free to host (Vercel + Supabase + GitHub). Public dashboard for everyone, staff area for coordinators and officers.

## What's new in this version

- **Redesign**: dark and gold theme taken from the ASTRA logo, animated with [Framer Motion](https://www.framer.com/motion/) (hero text reveal, parallax emblem, scroll reveals, counting numbers, growing bars, scroll progress bar).
- **About ASTRA section** on the home page: headline and text, inauguration date, **inauguration photo**, **full fund**, spent to date, remaining, weekly average and a **weekly spending chart**.
- **Coordinator login** (`/login`) now opens an **About ASTRA** editor at the top of the Staff area where any signed-in coordinator or officer can update the date, full fund, weekly spending, text and upload the inauguration photo. Changes show on the public page immediately.

### Extra setup for the new features

1. In Supabase SQL Editor run **`supabase/about.sql`** once (after `schema.sql`). It creates the settings table, the weekly spending table and a public `about` photo bucket (JPG/PNG/WebP, 5 MB).
2. Run `npm install` (this adds `framer-motion`) and redeploy.
3. Coordinators log in at `/login` with their college email and password, then use **About ASTRA** in the Staff area.

### Project links

The default project link is `https://github.com/Bunny-max-gif/ASTRA-STUDENTCOUNCIL`. Coordinators can replace it with a project-specific URL when submitting or editing a project. Approved project cards link to their saved URL on the public dashboard. For an existing Supabase database, run **`supabase/project_url.sql`** once in the SQL Editor before using this feature. New databases created from `supabase/schema.sql` already include the column.

## Setup (about 30 minutes)

1. **Supabase**: create a project at supabase.com (free plan). Open **SQL Editor**, paste all of `supabase/schema.sql`, click Run.
2. **Keys**: in Supabase go to **Project Settings > API**. Copy the Project URL and the `anon public` key. Never use the `service_role` key in this project.
3. **Run locally (optional)**: copy `.env.example` to `.env.local`, paste the two values, then `npm install` and `npm run dev`.
4. **GitHub**: create a new repository and upload this folder (`.env.local` is ignored by `.gitignore`).
5. **Vercel**: sign in with GitHub, import the repository, add the two environment variables from `.env.example`, click Deploy.
6. **Tell Supabase your site address**: Authentication > URL Configuration. Set Site URL to your Vercel link and add `https://YOUR-SITE/set-password` to Redirect URLs.
7. **Invite people**: Authentication > Users > Invite user, one college email each. Existing Auth users do not need another invite. Staff should set their own password using the invite or password-reset flow.
8. **Assign staff access**: copy `supabase/staff_access.template.sql` to `supabase/staff_access.sql`, replace the `example.invalid` addresses with invited users' emails, then run the copy in the SQL Editor. It assigns roles and coordinator club access, and stops with an explicit error if an email has not been invited. Re-running it safely updates those profiles. The filled `staff_access.sql` is ignored by Git because it contains staff contact details; never commit it or add passwords to it.
9. **Keep the free project awake**: in GitHub go to Settings > Secrets and variables > Actions, add `SUPABASE_URL` and `SUPABASE_ANON_KEY`. The included workflow pings the database every 3 days.
10. **Test**: log in as a coordinator and submit; log in as the Secretary and approve; open the public link and check it appears.

## Who can do what (enforced by the database, not the page)

| Role | Can do |
|---|---|
| Public | See approved items only |
| Coordinator | Add pending items for their own clubs only; see their own submissions |
| Secretary, Vice Secretary | Approve, reject, edit, delete |
| Treasurer | Set each club's budget; see all expenses |
| President, Vice President | See everything, including pending items |

## Good habits
- Use one shared club email for the Supabase, GitHub and Vercel accounts, and pass it to next year's council.
- Never put passwords in a spreadsheet. Use the invite and "Forgot password" flow.
- Export data monthly (Supabase > Table Editor > Export). The free plan has no automatic backups.
- Adding a new club or wing: add a row to the `clubs` table.
