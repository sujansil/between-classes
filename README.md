# Between Classes

I made this weekly planner for classes, study, Pioneers work, hobbies, meals and free time. I wanted the schedule to be editable from different devices without running my own server. The page is static HTML, CSS and JavaScript; Supabase handles email login and stores each person's blocks in Postgres.

A new account can receive 77 starter blocks once. The initialization record is separate from the blocks, so deleting your timetable will not silently recreate it. You can edit any block, mark non-class blocks complete for the current week, see a daily note and export your schedule as JSON.

## Set up your own copy

1. Create a Supabase project and run `schema.sql` in its SQL Editor. It creates the tables, row-level security policies and one-time initialization function.
2. Create your user in Supabase Authentication. The site has login but no public sign-up.
3. Copy `config.example.js` to `config.js` and enter the project URL and publishable/anon key. Use only the public key, never a service-role key.
4. Serve the repository directory with a static server:

```sh
python3 -m http.server 8080
```

Open `http://localhost:8080/` and sign in. The browser loads the Supabase JavaScript client from a CDN, so the first load needs network access. The database policies restrict each user to their own rows.

For GitHub Pages, publish the repository root from `main` in Settings → Pages. The URL will use the repository name, for example `https://YOUR_USERNAME.github.io/between-classes/`. Keep `config.js` available to the page, but keep passwords and secret keys out of it.

## Existing schedules and recovery

If an older project already has blocks, running `schema.sql` again does not replace them. If an account is empty but did not receive the starter timetable, see [README2.md](README2.md) for the manual seed. Do not run a seed on an account whose existing schedule matters.

Use **Export** periodically. JSON export gives you a copy, but this version does not offer a one-click JSON import; restoring records needs a deliberate database import. Supabase projects can pause after inactivity, so I would keep a separate backup of a timetable I rely on.

The daily note rotates from local calendar time in the browser; it does not need a scheduled job. Weekly completion is stored by week in Postgres. The page has no offline editing or conflict resolution for simultaneous edits on two devices.
