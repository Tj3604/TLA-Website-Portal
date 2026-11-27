# Tina's Little Angels Parent Portal (developer notes)

This is a static single-page app (`public/`) on Supabase: Auth, Postgres with row-level security, and a private Storage bucket. There's no build step and no server code, and it deploys to Cloudflare Pages as-is.

- `public/index.html`, `styles.css`, `app.js`: the UI is plain JS. All user data is rendered with `textContent`, never `innerHTML`.
- `public/config.js`: Supabase URL and anon/publishable key. Placeholders put the app in **demo mode**, which uses in-memory sample data.
- `public/vendor/supabase.js`: supabase-js 2.118.0 UMD build, served locally so there's no third-party script. Its MIT license is alongside.
- `public/_headers`: Cloudflare Pages security headers (CSP, nosniff, referrer, HSTS). Edit `frame-ancestors` to allow embedding in Wix.
- `supabase/schema.sql`: tables (`profiles`, `staff_emails`, `children`, `documents`, `messages`), triggers, RLS policies, the storage bucket and policies, and `setup_status()`. Run it in the SQL Editor; it's idempotent and safe to re-run on an existing project. The one edit before running is the `set_config('tla.owner_email', …)` line at the top; the seed block at the end inserts that email into `staff_emails` (and promotes an existing profile with it).

## Security model

- `profiles.approved` gates everything. New sign-ups start unapproved, and only an admin can change `approved` or `role`, since there's no client UPDATE policy on your own profile.
- Parents get select/insert/update on `children` where `parent_id = auth.uid()`. A trigger stops parents from setting `classroom` or changing `parent_id`.
- On `documents`, parents can select and insert for children they own. A trigger forces `uploaded_by = auth.uid()` and sets `source` (`center` if admin, otherwise `parent`). The insert policy also requires `storage_path` to start with the child's id. Only admins can delete.
- `messages` (message board): `kind` announcement/event/request; `audience` `all` or `family` (+ `family_id`, optional `child_id`). Check constraints: family audience needs `family_id`, `all` has none; events need `event_date`; requests must target one family. A trigger forces `created_by = auth.uid()`, freezes `created_by`/`created_at` on update, checks the child belongs to `family_id`, and requires `attachment_path` to be inside `messages/<id>/`. RLS: approved parents can SELECT rows where `audience = 'all'` or `family_id = auth.uid()`; only admins insert/update/delete. `status` (open/done) is for requests.
- Storage bucket `documents` is private, with a 10 MB limit and a MIME allow-list. Object paths are `<child_id>/<uuid>-<name>` or `messages/<message_id>/<uuid>-<name>`. Reads go through `can_read_path()`: admins; the approved owner of that child; or, for message attachments, an approved parent who can see that message and only for the exact `attachment_path`. Uploads go through `can_write_path()`: admins anywhere; parents only into their own child's folder, never `messages/`. Files are opened via 60-second signed URLs.
- Admin = `profiles.role = 'admin'` and `approved`. Staff are managed through `staff_emails` (admin-only RLS for select/insert/delete; no update). `handle_new_user` makes an email on that list an approved admin at sign-up. Insert trigger promotes an existing profile with that email; delete trigger demotes it to an approved parent. `profiles_guard` (BEFORE UPDATE) freezes `id`/`email`/`created_at` and blocks removing your own staff access or the last approved admin, whichever path is used (staff list delete, role change, or un-approving). Requires **Confirm email** to stay on in Supabase Auth: staff status is granted by email address, so email ownership must be verified.
- `setup_status()` (SECURITY DEFINER, executable by `anon`/`authenticated`) returns only `{has_admin, schema_version}`. The client calls it before login to drive the setup screen.
- Helper functions are `SECURITY DEFINER` with a pinned `search_path` and are read-only.

The RLS behaviour was verified against Postgres 16 with Supabase stand-ins: unapproved, approved, cross-family, admin, anon, removed-access, message-board, and staff-list cases (staff sign-up auto-admin, parents can't read/insert/delete `staff_emails` or self-promote, add promotes / remove demotes, can't remove self or the last admin, `setup_status` for anon). See `dev/test_rls.sql` in the source folder (96 checks); it isn't part of the deploy. Run it after loading the stand-ins and `schema.sql` with the owner email replaced by `tina@example.com`.

## Setup diagnostics (live mode)

`app.js` runs `checkConfig()` (URL must be `https://<ref>.supabase.co`, key present and not a `sb_secret_` key), then `checkSetup()`, which POSTs `/rest/v1/rpc/setup_status` with the anon key and maps the response to a full-page setup card: network failure → unreachable/paused; 401/403 or "Invalid API key" → bad key; `PGRST202`/`PGRST205`/`42P01`/`42883` → schema not run; `schema_version` < 3 → outdated; `has_admin = false` → notice on the login/sign-up screens, plus a full card for any logged-in non-admin. Demo mode is used only when **both** connection values are still placeholders.

## Tests

- `dev/test_rls.sql`: database rules (see above).
- Browser click-through (Playwright, demo mode, 1280 and 390 px): parent message board, upload flows, child pages and forms; staff approvals, messages (all kinds, attachments, mark received, delete), children search/filter, families, family tabs, and the staff tab (add, duplicate/invalid, promote an existing parent, remove invitation, remove staff, no self-remove). Plus horizontal-overflow checks, an axe-core scan (no serious or critical issues), and every setup-diagnostic state via mocked Supabase responses.

## Not included (by design)

- No email or push notifications for new sign-ups or new messages. Staff check the Approvals tab; parents see messages when they log in. Either could be added later with a Supabase database webhook.
- No billing. The center handles billing outside the portal.
- Parents can't delete. Deletion is done by an admin in the Supabase dashboard.
- No audit log or file virus scanning.

## Deploying on Cloudflare
- Static site, no build step. Assets live in `public/`; `public/_headers` sets security headers (works on Pages and Workers static assets).
- **Workers (Git / Workers Builds):** `wrangler.jsonc` serves `./public` as static assets. Build command: none. Deploy command: `npx wrangler deploy`. Local preview: `npm install && npm run dev`. Check config: `npm run check` (`wrangler deploy --dry-run`).
- **Pages (Git):** framework preset None, build command blank, output directory `public`.
- Tested with wrangler 4.156.0: dry-run deploy passes; `wrangler dev` serves the app with the CSP/nosniff/referrer headers from `_headers`.
