# Between Classes: manual starter timetable

The normal first login calls `initialize_my_planner` from `schema.sql`. It inserts the 77 starter blocks only once for a new account. If that function was not installed when you first logged in, use this note to seed the account manually.

1. Make sure `schema.sql` has been run and your user exists in Supabase Authentication.
2. Check whether the account already has blocks. Export or back up anything you want to keep.
3. Open `seed.sql`, replace `REPLACE_WITH_YOUR_LOGIN_EMAIL` with your login email, and run it in the Supabase SQL Editor.
4. Reload the website.

`seed.sql` skips a nonempty timetable. It is intended for an empty account, not for merging defaults into a custom schedule. Editing or deleting blocks later does not automatically seed them again.

The daily note already lives in `app.js` and needs no database migration. See [README.md](README.md) for the full setup and backup notes.
