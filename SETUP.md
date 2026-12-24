# The 2027 Golf Tour — Setup

## Free hosting plan
- Website: GitHub Pages
- Shared database and email-link authentication: Supabase Free
- All four authenticated league members have equal access.

## 1. Create Supabase project
Create a free project at https://supabase.com.

## 2. Create the database
Open Supabase **SQL Editor**, paste the full contents of `supabase-schema.sql`, and run it. Row Level Security is enabled; authenticated users can read, add, edit, and delete scorecards.

## 3. Configure email sign-in
In Supabase Authentication, enable Email. Under URL Configuration, add the eventual GitHub Pages URL to Redirect URLs. Invite the four players' email addresses. Free-plan email sending has limits; configure custom SMTP if needed.

## 4. Publish with GitHub Pages
Create a GitHub repository named `2027-golf-tour`, upload `index.html`, `supabase-schema.sql`, and `SETUP.md` to the root. In repository Settings → Pages, choose Deploy from a branch, `main`, `/ (root)`.

## 5. Connect
Open the live site → Connection Setup. Paste Supabase Project URL and the **publishable** key (or legacy anon key), never the service-role key. Connect, then sign in with the invited email address.

## League rules
Regular finish: 10 / 7 / 5 / 3. Major finish: 20 / 14 / 10 / 6. Birdie: 1 regular / 2 Major. Eagle: 3. Hole-in-one: 10. 2v2: 10 points per winning player, 7 per losing player. Achievement bonuses remain individual. Majors: outings 5, 10, 15, 20.

## Current release notes
This is a working first release: cloud-backed scorecard persistence, score entry, points, leaderboard, 20-outing schedule, Majors, player list, and pairing rotation. Dates are entered with each scorecard. The first release does not yet include hole-by-hole scoring, handicap calculations, a dedicated quarterly championship, scorecard audit history, or push updates while a page is open (reload to fetch the latest shared data).


## Connection already configured
The supplied `index.html` has the Supabase Project URL and publishable key pre-filled. The publishable key is intended for browser use; never add a Supabase secret or service-role key to this site.
