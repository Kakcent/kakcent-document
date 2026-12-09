# Google sign-in: setup, verification and rollback

**Status:** The code is complete and switched **off** (`NEXT_PUBLIC_GOOGLE_AUTH_ENABLED=false`).
It has been reviewed and unit-tested but **never run against a real Google client**,
because that needs a Google Cloud project and Supabase dashboard access. Follow this
document once per environment, then complete the checks in section 6 before telling
users about it.

Covers FR-01 "supported OAuth login" and the OAuth gate in ADR-002.

## 1. How it works

```
Login page ──"Continue with Google"──▶ googleSignInAction        (server action)
                                         │  builds  {SITE_URL}/api/auth/callback?flow=oauth&next=/{locale}/...
                                         │  asks Supabase for the Google URL (PKCE: stores a verifier cookie)
                                         ▼
                                      Google account chooser and consent
                                         ▼
                      https://<project-ref>.supabase.co/auth/v1/callback      (Supabase, not this app)
                                         ▼
                      {SITE_URL}/api/auth/callback?code=...&flow=oauth&next=...
                                         │  exchanges code + verifier cookie for a session
                                         │  refuses a disabled account
                                         │  first sign-in: sets language and name on the new profile
                                         ▼
                                      /{locale}/dashboard   (or the page the user was sent to log in for)
```

| Piece                                                         | File                                                                                           |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Button (renders nothing while the flag is off)                | `src/features/auth/components/google-button.tsx`                                               |
| Start of the flow                                             | `src/features/auth/oauth-action.ts`                                                            |
| Redirect and `next` validation (pure, tested)                 | `src/features/auth/redirects.ts`                                                               |
| Return from Google, session, errors                           | `src/app/api/auth/callback/route.ts`                                                           |
| First-time profile defaults, sign-in method shown in Settings | `src/features/auth/sign-in-info.ts`                                                            |
| Profile row creation                                          | trigger `public.handle_new_user()` in `supabase/migrations/20261115000006_admin_integrity.sql` |

Facts worth knowing before you start:

- **Two different redirect addresses exist.** Google redirects to **Supabase**
  (`.../auth/v1/callback`). Supabase then redirects to **this app**
  (`/api/auth/callback`). The first goes into Google Cloud, the second into the
  Supabase allow-list. Mixing them up is the most common setup error.
- **`NEXT_PUBLIC_SITE_URL` must be the exact origin users browse.** The PKCE verifier
  cookie is set on the origin where the user clicked the button. If the site URL is
  `https://www.example.com` but the user is on `https://example.com` (or on a preview
  deployment URL, or on `127.0.0.1` instead of `localhost`), the callback lands on an
  origin without that cookie and sign-in fails with "Google sign-in did not complete".
- **`NEXT_PUBLIC_*` values are compiled into the build.** Changing the flag or the site
  URL needs a rebuild and redeploy, not only a restart.

## 2. Google Cloud

Do this in the Google account that should own the integration (not a personal one).

1. Open <https://console.cloud.google.com/>, create a project (for example
   `kakcent-auth`) or select the existing one.
2. **Consent screen** (APIs & Services → OAuth consent screen; newer consoles call this
   "Google Auth Platform" with the tabs Branding, Audience, Data Access):
   - User type / Audience: **External**.
   - App name: `Kakcent` (shown to users). User support email and developer contact
     email: an address that is monitored.
   - App logo: optional. Uploading one can trigger Google's brand verification; leave
     it out for the first launch if you want to avoid the wait.
   - Authorised domains: the app's domain (for example `kakcent.app`) and
     `supabase.co`.
   - App home page, privacy policy and terms links: required before publishing.
   - Scopes / Data Access: only `openid`, `.../auth/userinfo.email` and
     `.../auth/userinfo.profile`. These are non-sensitive, so no Google security
     review is needed.
   - While the publishing status is **Testing**, only the accounts listed under "Test
     users" can sign in. Add your own account now. Press **Publish app** (status "In
     production") before real users try it.
3. **OAuth client** (APIs & Services → Credentials → Create credentials → OAuth client
   ID; or Google Auth Platform → Clients → Create client):
   - Application type: **Web application**. Name: `Kakcent web`.
   - **Authorised JavaScript origins** (the app's own origins, no path, no trailing slash):

     | Environment | Value                   |
     | ----------- | ----------------------- |
     | Local       | `http://localhost:3000` |
     | Production  | `https://<your-domain>` |

   - **Authorised redirect URIs** (Supabase's callback, exact match including path):

     | Environment             | Value                                                |
     | ----------------------- | ---------------------------------------------------- |
     | Local Supabase CLI      | `http://127.0.0.1:54321/auth/v1/callback`            |
     | Hosted Supabase project | `https://<project-ref>.supabase.co/auth/v1/callback` |

     The hosted value is shown, ready to copy, in the Supabase dashboard on the Google
     provider page ("Callback URL (for OAuth)"). If local development uses the hosted
     project instead of the CLI, the local row is not needed.

   - Create, then copy the **Client ID** and **Client secret**. The secret belongs in
     Supabase only. It is never put in `.env.local`, in Vercel, or in this repository.

Use a separate OAuth client (or at least a separate Supabase project) for production
and for development, so a leaked development secret cannot affect production.

## 3. Supabase

### Hosted project (dashboard)

1. **Authentication → Sign In / Providers → Google**: enable it, paste the Client ID
   and Client secret, leave "Skip nonce checks" off, save.
2. **Authentication → URL Configuration**:
   - **Site URL**: the production origin, identical to `NEXT_PUBLIC_SITE_URL`
     (for example `https://kakcent.app`).
   - **Redirect URLs**: add every origin the app is served from:

     | Environment | Value                      |
     | ----------- | -------------------------- |
     | Production  | `https://<your-domain>/**` |
     | Local       | `http://localhost:3000/**` |

     The app sends users back to `/api/auth/callback?flow=oauth&next=...`; the `**`
     covers the path and the query string. If a URL is missing from this list Supabase
     silently falls back to the Site URL and the user lands on the home page signed out.
3. **Authentication → Sign In / Providers → Email**: leave "Confirm email" **on** in
   production. Account linking (section 5) relies on verified email addresses.

### Local Supabase CLI

`supabase/config.toml` already allows `http://localhost:3000/**`. Add the provider
(do not commit a real secret; the value is read from the shell environment):

```toml
[auth.external.google]
enabled = true
client_id = "<client-id>.apps.googleusercontent.com"
secret = "env(SUPABASE_AUTH_EXTERNAL_GOOGLE_SECRET)"
skip_nonce_check = false
```

Then `supabase stop` and `supabase start` with `SUPABASE_AUTH_EXTERNAL_GOOGLE_SECRET`
set in that shell.

## 4. Application environment

Set in `.env.local` (local) and in the hosting provider's environment settings
(production), then rebuild:

```
NEXT_PUBLIC_SITE_URL=https://<your-domain>      # http://localhost:3000 locally; no trailing path
NEXT_PUBLIC_GOOGLE_AUTH_ENABLED=true
```

Nothing else is needed. The Google client ID and secret are **not** application
environment variables. `.env.example` keeps the flag at `false`.

Preview deployments: their URLs differ from `NEXT_PUBLIC_SITE_URL`, so Google sign-in
cannot complete there. Keep the flag `false` for preview environments.

## 5. Behaviour to expect

- **First-time Google user.** Supabase creates the auth user; the database trigger
  creates the `profiles` row (role `user`, language `km`, name from the email address).
  The callback then, for a profile created in the last two minutes only, sets the
  language to the one the login page was shown in and the name to the one Google
  returned. Timezone stays `Asia/Phnom_Penh`, display currency `USD`; both are editable
  in Settings.
- **Email already has a password account (verified).** Google returns a verified
  email, so Supabase links the Google identity to the **same** user. All data stays;
  afterwards both methods work, and Settings shows "Email and password" and "Google".
- **Email has a password account that was never confirmed.** Supabase removes the
  unconfirmed password identity when the verified Google identity arrives (this stops
  someone from pre-registering another person's address). The account continues as
  Google-only; the user can add a password again with "Forgot password".
- **Google-only user wants a password.** "Forgot password" sends a reset link to the
  address; after choosing a password they can sign in either way. Settings may keep
  listing only "Google", because Supabase reports linked identities, not passwords.
- **Disabled account.** The callback signs the session out again and the login page
  shows "This account is disabled".
- **User presses Cancel at Google.** Back on the login page with "Google sign-in was
  cancelled". Any other failure shows "Google sign-in did not complete".
- **Sign-out.** Ends the Kakcent session on this device only. It does not sign the
  browser out of Google. The next "Continue with Google" always shows Google's account
  chooser (`prompt=select_account`), so a different account can be picked on a shared
  device.
- **`next` parameter.** Only plain in-app paths are accepted
  (`src/features/auth/redirects.ts`); anything else becomes the dashboard. The site
  origin is always prefixed by the server, so the callback cannot redirect off-site.

## 6. Verify

Run on local first, then repeat on production.

1. `npm test -- src/features/auth` passes (redirect validation and profile defaults).
2. The login and sign-up pages show "Continue with Google". With the flag off they do not.
3. **New user:** sign in with a Google account that has never used Kakcent. Expect the
   dashboard, in the language the login page was in. In Settings: name from Google,
   sign-in method "Google", email "Verified". In Supabase → Authentication → Users the
   user has provider `google`; in `profiles` there is exactly one row for it.
4. **Return path:** signed out, open `/en/transactions`, get sent to login, continue
   with Google. Expect to land on `/en/transactions`.
5. **Linking:** create a password account, confirm its email, sign out, continue with
   Google using the same address. Expect the same data, and both methods in Settings.
   Supabase shows one user with two identities.
6. **Cancel:** press Cancel on Google's screen. Expect the login page with the
   cancelled message and no session.
7. **Open redirect:** visit
   `/api/auth/callback?flow=oauth&next=//example.com` and
   `/en/login?next=https://example.com` (then sign in). Both must stay on the site.
8. **Sign-out:** sign out, press Back. Protected pages must redirect to login.
9. **Disabled account:** disable a Google user in the admin site, then sign in with it.
   Expect the disabled message.
10. Installed PWA on a phone: repeat step 3 from the home-screen app. The flow leaves
    the app window for Google and must return to it signed in.

If step 3 fails with "Google sign-in did not complete", check in this order: the
redirect URI in Google matches Supabase's callback exactly; the app URL is in the
Supabase redirect allow-list; `NEXT_PUBLIC_SITE_URL` equals the origin in the address
bar; the build was made after the variables were set. Supabase → Logs → Auth shows the
provider's own error text.

## 7. Roll back

Fast, no data change:

1. Set `NEXT_PUBLIC_GOOGLE_AUTH_ENABLED=false` and redeploy. The button disappears and
   the server action refuses to start the flow.
2. Optional, to stop the provider entirely: disable Google under Supabase →
   Authentication → Providers. Existing sessions keep working until they expire.

Effects on users: accounts with both methods sign in with their password as before.
**Google-only accounts have no password**; they regain access with "Forgot password",
which works because their email is verified. Nothing is deleted, identities stay
linked, and switching the flag back on restores Google sign-in for them.

To retire the integration completely, also delete the OAuth client in Google Cloud.
Do this last: it immediately breaks sign-in for any environment still using it.

## 8. Not verified from the code alone

- The whole round trip against a real Google client (sections 2, 3 and 6).
- Supabase's automatic identity linking and its handling of unconfirmed accounts are
  platform behaviour described in Supabase's documentation, not something this
  repository's tests exercise. Confirm with check 5 in section 6. The same applies to
  a Google-only user setting a password through "Forgot password".
- Console labels in Google Cloud and Supabase change over time; the values to enter
  do not.
