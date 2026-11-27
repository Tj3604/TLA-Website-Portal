# Launch guide for Grace

Hi Grace! This guide takes the Tina's Little Angels parent portal from "built" to "families are using it." Do it whenever you're ready, after the website is finished.

**Total time:** about 1½ to 2 hours, spread over a couple of sittings. You don't need to know any coding. Wherever a step says to edit or paste something, it tells you exactly what.

**You'll be the admin.** In this guide, admin and staff mean the same thing. The email you put in Step 3 becomes the portal's first staff account. From inside the portal you can then add Tina and anyone else.

## What the pieces are

- **Supabase** holds the logins, child records, messages, and uploaded files. Think of it as a locked filing cabinet.
- **Cloudflare** shows the portal's web pages, at an address like `tla-parent-portal.pages.dev` or `portal.yourdomain.com`.
- **GitHub** stores the portal's files. When a file changes there, Cloudflare updates the site by itself.
- **Your Wix site** gets a "Parent Portal" button that links to it.

**How privacy works:** parents sign up, and staff approve them before they can see anything. After that, the database itself only shows each parent their own children, their own files, and the messages meant for them. Files are never public. Each time someone opens one, they get a link that stops working after 60 seconds.

---

## Step 1: Create the accounts in the center's name (15 min)

Use the center's email for all three accounts, so Tina's Little Angels owns them.

1. **GitHub** (github.com): sign up for free. Then pick one way to get the portal's files:
   - **Easiest:** ask Thomas to **transfer** his copy (github.com/Tj3604/TLA-Website-Portal) to your account. He goes to **Settings → General → Transfer ownership**. You accept the email, and the files are yours.
   - **Or upload them yourself:** create a new **private** repository named `tla-parent-portal`. Unzip `tla-parent-portal.zip` and drag **everything inside it** onto the repository page, then click **Commit changes**. Drag the `public` and `supabase` **folders themselves**. The "choose your files" button can't upload folders.
2. **Supabase** (supabase.com): sign up for free.
3. **Cloudflare** (dash.cloudflare.com): sign up for free.

## Step 2: Create the Supabase project (10 min)

1. In Supabase, click **New project**.
   - Name it `tinas-parent-portal`.
   - Create a strong database password and save it somewhere safe, like a password manager.
   - Pick the **East US** region.
2. **Choose a plan:**
   - **Free** is fine for setting up and testing. Free projects **pause after a week of no use** and have **no automatic backups**.
   - **Pro (about $25/month)** never pauses and backs up every day. Switch to Pro **before real families start using it.**

## Step 3: Put your email in and set up the database (5 min)

1. Open `supabase/schema.sql` in a plain text editor (TextEdit or Notepad), or on GitHub (click the file, then the pencil icon).
2. Near the very top there's a big box of `#` signs. Just below it is this line:

   ```
   select set_config('tla.owner_email', 'YOUR-EMAIL-HERE@example.com', false);  -- <<< CHANGE THIS EMAIL
   ```

   Replace `YOUR-EMAIL-HERE@example.com` with **the email you'll log in to the portal with**. Keep the quote marks. That's the only edit in the file.
3. In Supabase, open **SQL Editor → New query**. Paste in **everything** from `schema.sql` and click **Run**.
4. At the bottom you should see "Success", plus a line saying your staff email was saved.

It's safe to run this file again at any time, for example if Thomas sends an updated one. It keeps all your data.

## Step 4: Login and email settings (20 min)

1. Go to **Authentication → Sign In / Providers → Email**. Make sure **Confirm email** is turned **on**. This matters: it proves each person owns their email, so nobody can sign up as you.
2. Go to **Authentication → URL Configuration**:
   - Set **Site URL** to the portal's address.
   - Add that same address under **Redirect URLs**.

   You'll get the address in Step 6, so come back and fill this in then.
3. **Required before inviting families: connect your own email sender.** Each family gets a confirmation email when they sign up, and another when they reset a password. Supabase's built-in sender is only for testing and sends just a few emails an hour, so with about 50 families most emails wouldn't arrive.
   - Go to **Authentication → Emails → SMTP Settings** and turn on **custom SMTP**.
   - Use any email-sending service, such as Google Workspace, Microsoft 365, Resend, or Brevo. It gives you a host, port, username, and password to paste in.
   - Set the sender to something like `portal@yourcenter.com`, named "Tina's Little Angels."

## Step 5: Connect the portal to the database (5 min)

1. In Supabase, open **Project Settings → API Keys**. Copy:
   - The **Project URL**, which looks like `https://abcdefgh.supabase.co`.
   - The **publishable key** (or, on the "Legacy" tab, the **anon public** key).
2. Open `public/config.js` (on GitHub: click it, then the pencil icon). Replace `https://YOUR-PROJECT.supabase.co` and `YOUR-ANON-OR-PUBLISHABLE-KEY` with your two values. Keep the quote marks.
3. Optional settings in the same file:
   - `CENTER_WEBSITE`: your Wix site address. This adds a "Back to website" link.
   - `LOGO_URL`: put your logo file in the `public` folder and type its name here, like `"logo.png"`.
4. Save (on GitHub, click **Commit changes**).

> ⚠️ **Never** paste the `secret` or `service_role` key into the portal. Those keys skip all the privacy rules.

Until both values are filled in, the portal runs as a **demo** with made-up families and saves nothing.

## Step 6: Put it online with Cloudflare (10 min)

1. In Cloudflare, open **Workers & Pages → Create**. Choose **Import a repository** (or **Connect to Git**), sign in to GitHub when asked, and pick your portal repository.
2. Use whichever screen Cloudflare shows you:
   - **Workers:** leave the **Build command** blank. The **Deploy command** is `npx wrangler deploy`, which is usually filled in already.
   - **Pages:** set **Framework preset** to None, leave the **Build command** blank, and set the **Build output directory** to `public`.
3. Click **Deploy**. After about a minute you get an address like `tla-parent-portal.<name>.workers.dev` or `tla-parent-portal.pages.dev`.
4. Go back to **Step 4, item 2** and put this address in Site URL and Redirect URLs.

From now on, any change you commit on GitHub goes live in about a minute.

## Step 7: Sign up as staff, then add Tina (5 min)

1. Open the portal, click **Request access**, and sign up with **the same email you put in Step 3**.
2. Click the confirmation link in your email. You land in the **Center dashboard** as staff. There's no approval wait for you.
3. Open the **Staff** tab, type Tina's email, and click **Add staff member**. When Tina signs up with that email, she gets staff access right away.

## Step 8: Add the portal to your Wix site (10 min)

1. In the Wix editor, add a menu item or button called **Parent Portal** that links to the portal's address.
2. **Optional:** use a nicer address like `portal.tinaslittleangels.com`.
   - In Cloudflare, open your project's **Custom domains** (on Workers: **Settings → Domains & Routes → Add → Custom domain**) and follow the steps. If your domain is managed by Wix, Cloudflare tells you which **CNAME** record to add in Wix's DNS settings.
   - Then update the address in **Step 4, item 2**.

## Step 9: Test with two pretend families (20 min)

Use two email addresses you can check, such as personal ones.

- [ ] Sign up as Pretend Parent A. Confirm you see "almost in" and nothing else.
- [ ] As staff, approve A. A adds a child and uploads a test PDF.
- [ ] Sign up and approve Pretend Parent B. Confirm B **can't** see A's child, files, or messages.
- [ ] As staff, post an announcement with an attachment to all families. Both A and B see it and can open the file.
- [ ] As staff, send A a document request. Only A sees it. A clicks **Upload now** and uploads. You mark it **received**.
- [ ] Post an event for next week. It shows under **Upcoming events** for both families.
- [ ] Log out and try opening the portal. It asks you to log in.
- [ ] Clean up: delete both pretend users in Supabase under **Authentication → Users**. This also removes their children and document records.

## Step 10: Invite families

Send families the portal link along with a short note asking them to click **Request access**. Approve each one in the **Approvals** tab when you recognize them.

---

## How to…

- **Approve a family:** Center dashboard → **Approvals** → **Approve**. Only approve people you recognize.
- **Post an announcement or event:** **Messages** tab → choose **Announcement** or **Event** → **Send to: All families** → **Post**. Events need a date. You can attach a file to either.
- **Ask a family for a document:** **Messages** tab → **Document request** → pick the family (and child, if it's about one child) → **Send request**. Or open the family (**Families → Open**) and click **Request a document**. When they upload it, click **Mark received**.
- **Send a document to everyone** (newsletter, handbook): post an **Announcement** to **All families** and attach the file.
- **Send a document to one family:** **Families → Open** → **Documents** tab → pick the child → upload.
- **Add staff:** **Staff** tab → enter their email → **Add staff member**. They sign up with that email and they're staff.
- **Remove staff:** **Staff** tab → **Remove** next to their name. They keep their login but lose staff access. You can't remove yourself, and the portal always keeps at least one staff member.
- **Remove a family** (they left the center): **Families** → **Remove access**. Their records stay saved, but they can't log in to see them.
- **Find someone fast:** the **Children** and **Families** tabs have search boxes, and Children has a classroom filter.

## If something goes wrong

The portal checks its own setup. If something isn't finished, it shows a page titled **"The portal isn't finished being set up"** that says what's wrong:

| The page says… | What to do |
|---|---|
| The connection settings aren't filled in correctly | Step 5: paste the Project URL and publishable key into `public/config.js`, then commit. |
| The portal can't reach its database | Check the Project URL for typos. If the Supabase project says **Paused**, click **Restore** (free projects pause after a week; Pro doesn't). |
| The database didn't accept the portal's key | Step 5: copy the **publishable** (or anon public) key again. Not the secret key. |
| The database hasn't been set up yet | Step 3: run `schema.sql` in Supabase's SQL Editor. |
| The database setup is out of date | Step 3: run the newest `schema.sql` again. It keeps your data. |
| No staff account exists yet | Step 3: put your email on the line at the top of `schema.sql` and run it again. Then sign up with that exact email (Step 7). |

**Other problems:**

- **Families say they never got the confirmation email:** set up custom SMTP (Step 4, item 3), and ask them to check spam.
- **Locked out of staff (last resort):** in Supabase's SQL Editor, run this line, with your email in place of the example:

  ```
  insert into public.staff_emails (email) values (lower('you@example.com')) on conflict do nothing; update public.profiles set role = 'admin', approved = true where email = lower('you@example.com');
  ```

## What the center is responsible for

- Keeping the Supabase, Cloudflare, and GitHub accounts and billing current.
- Being on Supabase **Pro** for daily backups once real families use it.
- Approving only people you recognize, and removing access when a family leaves.
- Not putting sensitive ID numbers (like Social Security numbers) in notes or uploads.
