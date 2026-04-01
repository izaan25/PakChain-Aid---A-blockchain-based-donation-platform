## Supabase Setup Guide for PakChain Aid

This guide walks you through creating and configuring a fresh Supabase project so it works seamlessly with this PakChain Aid codebase.

---

### 1. Create a new Supabase project

- **Go to**: [https://supabase.com/dashboard](https://supabase.com/dashboard)
- **Steps**:
  - Create / log into your Supabase account.
  - Click **New project**.
  - Choose an organization (or create one).
  - Choose a **strong database password** and store it in a safe place (e.g. password manager).
  - Select a **Region** close to your main users.
  - Click **Create new project** and wait for provisioning to finish.

**Resources**:
- Supabase quickstart: [https://supabase.com/docs/guides/getting-started/quickstarts](https://supabase.com/docs/guides/getting-started/quickstarts)

---

### 2. Get your Supabase URL and anon key

You’ll need these values to connect this Vite app to your new Supabase project.

- In the Supabase dashboard for your project:
  - Go to **Settings → API**.
  - Under **Project URL**, copy the **`https://...supabase.co`** URL.
  - Under **Project API keys**, copy the **`anon public`** key.

In this project, you’ll typically configure these in an `.env` file (if not already wired):

```bash
VITE_SUPABASE_URL=https://YOUR-PROJECT-REF.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_ANON_KEY_HERE
```

> After editing `.env`, restart `npm run dev` so Vite picks up changes.

**Resources**:
- API keys & URL docs: [https://supabase.com/docs/guides/api](https://supabase.com/docs/guides/api)

---

### 3. Configure Auth (email OTP + password)

PakChain Aid uses **Supabase Auth** with:
- Email-based **OTP (magic link / code)** for signup/verify.
- Password-based login (user sets a password after OTP verification).

1. In your Supabase project:
   - Go to **Authentication → Providers → Email**.
   - Ensure **Email OTP** / **Magic Link** is **enabled**.
   - You can leave “Confirm email” on for better security, or off for easier testing.

2. Configure redirect URLs:
   - Under **Authentication → URL Configuration**:
     - Add the site URL for production, e.g. `https://your-domain.com`.
     - For local dev, add: `http://localhost:5173` (or the port you use).

3. (Optional but recommended) Configure email templates:
   - In **Authentication → Email Templates**, customize the subject/body for:
     - Signup / Magic Link.
     - OTP / Code emails.

**Resources**:
- Email auth: [https://supabase.com/docs/guides/auth/auth-email](https://supabase.com/docs/guides/auth/auth-email)
- Redirect URLs: [https://supabase.com/docs/guides/auth/auth-redirect-urls](https://supabase.com/docs/guides/auth/auth-redirect-urls)

---

### 4. Initialize database schema

PakChain Aid expects the tables defined in:
- `supabase/init_database.sql`
- Existing migration files in `supabase/migrations/`

#### 4.1. Run core schema (`init_database.sql`)

1. Open this repo’s `supabase/init_database.sql` file and review it.
2. In Supabase Dashboard:
   - Go to **SQL → New query**.
   - Paste the entire contents of `init_database.sql`.
   - Click **Run**.

This will create (if not existing):
- `public.users`
- `public.campaigns`
- `public.donations`
- `public.admins`
- `public.analytics_cache`

#### 4.2. Run migration SQL files (if not already applied)

In `supabase/migrations/` you’ll see files such as:
- `20251119135815_create_pakchain_aid_tables.sql`
- `20251120000000_create_admin_table.sql`
- `20251120000001_add_receiving_wallet_to_campaigns.sql`
- `20251120000002_add_user_blocking.sql`
- `20251120000004_add_unique_auth_user_id.sql`

For a fresh project, you can either:
- **Option A:** Run each file manually in **SQL → New query** (copy–paste then **Run**), in timestamp order.
- **Option B:** Use Supabase CLI migrations (advanced; optional).

At minimum, ensure you run:
- `20251120000004_add_unique_auth_user_id.sql` after the `users` table exists.

**Resources**:
- SQL editor: [https://supabase.com/docs/guides/database/sql-editor](https://supabase.com/docs/guides/database/sql-editor)
- Migrations: [https://supabase.com/docs/guides/cli/local-development](https://supabase.com/docs/guides/cli/local-development)

---

### 5. Configure RLS and policies

PakChain Aid expects practical Row Level Security (RLS) policies that allow:
- Users and donations to be inserted from the frontend.
- Reasonable read access for dashboards and analytics.

#### 5.1. Users & Donations RLS

1. Open `supabase/fix_rls_policies.sql`.
2. In Supabase:
   - Go to **SQL → New query**.
   - Paste the contents of `fix_rls_policies.sql`.
   - Click **Run**.

This will:
- Enable RLS on `public.users` and `public.donations`.
- Drop any old policies with conflicting names.
- Create:
  - `Users select`, `Users insert`, `Users update own`.
  - `Donations select`, `Donations insert`, `Donations update own`.

This setup:
- Allows **anon + authenticated** to insert users/donations (with auth checks on `auth_user_id`).
- Allows reading users/donations for dashboards and analytics.

#### 5.2. Campaigns RLS

1. Open `supabase/fix_campaigns_rls.sql`.
2. In Supabase:
   - **SQL → New query**, paste `fix_campaigns_rls.sql`, then **Run**.

This will:
- Enable RLS on `public.campaigns`.
- Allow **select** for `anon` and `authenticated`.
- Allow **insert** by authenticated users.
- Allow **update** by:
  - The creator (`created_by = auth.uid()`).
  - Rows with `created_by IS NULL` (treated as admin-seeded).

**Resources**:
- RLS docs: [https://supabase.com/docs/guides/auth/row-level-security](https://supabase.com/docs/guides/auth/row-level-security)

---

### 6. Create an initial admin user

The app uses an `admins` table with **SHA‑256 password hashes**.

1. Verify `admins` table exists:
   - In Supabase, go to **Table Editor → public → admins**.
   - If missing, rerun the admin-related SQL from `init_database.sql` and `20251120000000_create_admin_table.sql`.

2. Generate a SHA‑256 hash for your desired admin password:
   - Open your browser console (F12) on any page.
   - Run:

   ```js
   async function sha256(pwd) {
     const enc = new TextEncoder();
     const data = enc.encode(pwd);
     const buf = await crypto.subtle.digest('SHA-256', data);
     return Array.from(new Uint8Array(buf)).map(b => b.toString(16).padStart(2, '0')).join('');
   }
   sha256('your-admin-password-here').then(console.log);
   ```

   - Copy the resulting hex string (the password hash).

3. Insert an admin row:
   - In Supabase **SQL → New query**, run something like:

   ```sql
   insert into public.admins (username, password_hash, email, full_name, is_active)
   values (
     'pakchainadmin',
     'PASTE_GENERATED_HASH_HERE',
     'admin@example.com',
     'PakChain Admin',
     true
   );
   ```

4. Test admin login in the app:
   - Run `npm run dev`.
   - Open the app → click **Admin**.
   - Use the username and password you configured above.

**Resources**:
- Table editor: [https://supabase.com/docs/guides/database/tables](https://supabase.com/docs/guides/database/tables)

---

### 7. Enable Realtime for campaigns/donations (optional but recommended)

The frontend listens for realtime changes on `campaigns` (and you can extend it to donations).

1. In Supabase:
   - Go to **Database → Replication → Realtime**.
   - Enable Realtime for:
     - `public.campaigns`
     - (Optionally) `public.donations`

2. Choose **INSERT/UPDATE/DELETE** events as needed.

**Resources**:
- Realtime: [https://supabase.com/docs/guides/realtime](https://supabase.com/docs/guides/realtime)

---

### 8. Check CSP and allowed origins

This project’s CSP expects your Supabase domain:

- In `index.html` and `vite.config.ts` the `connect-src` list should include your project:
  - `https://ebhezntthybdamitvamr.supabase.co`
  - `wss://ebhezntthybdamitvamr.supabase.co`

If you ever change projects and get a new ref, update:

- `index.html` `<meta http-equiv="Content-Security-Policy" ...>`
- `vite.config.ts` `server.headers['Content-Security-Policy']`

Replace `ebhezntthybdamitvamr` with your new **project ref**.

**Resources**:
- CSP reference: [https://developer.mozilla.org/docs/Web/HTTP/CSP](https://developer.mozilla.org/docs/Web/HTTP/CSP)

---

### 9. Wire environment variables and run the app

1. Ensure `.env` (or `.env.local`) contains:

```bash
VITE_SUPABASE_URL=https://YOUR-PROJECT-REF.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_ANON_KEY_HERE
```

2. Install dependencies and run dev server:

```bash
npm install
npm run dev
```

3. Test flows:
   - **Signup**: email + display name → OTP → set password → sign in by password.
   - **User record**: verify `public.users` has `auth_user_id` + `email`.
   - **Campaigns**: create / update / toggle via Admin dashboard (no RLS errors).
   - **Donations**: make a test donation and see it in `public.donations`.
   - **Admin**: log in with your admin credentials and manage data.

---

### 10. Helpful Supabase resources

- Auth overview: [https://supabase.com/docs/guides/auth](https://supabase.com/docs/guides/auth)
- Database & SQL: [https://supabase.com/docs/guides/database](https://supabase.com/docs/guides/database)
- Realtime: [https://supabase.com/docs/guides/realtime](https://supabase.com/docs/guides/realtime)
- TypeScript client: [https://supabase.com/docs/reference/javascript](https://supabase.com/docs/reference/javascript)


