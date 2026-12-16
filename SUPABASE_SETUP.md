# SWIMTRACK cloud sync setup

## 1. Create the database table
Open the Supabase project SQL Editor and run the SQL in `supabase/schema.sql`.

The table uses one JSONB snapshot per authenticated user. Row Level Security restricts every operation to `auth.uid() = user_id`.

## 2. Email authentication
In Authentication → Providers, enable Email. If email confirmation is enabled, new users must confirm their email before signing in.

## 3. Google authentication
In Authentication → Providers → Google, enable Google and enter the OAuth Client ID and Client Secret from your Google Cloud OAuth client. Do not put the Google Client Secret in this repository.

In Authentication → URL Configuration:
- Add the deployed site URL to Site URL / Redirect URLs.
- Add the exact GitHub Pages callback URL, for example `https://swimtrack587.github.io/swimtrack/`.

In Google Cloud Console, add the Supabase callback URL shown by the Supabase Google provider setup as an authorized redirect URI.

## 4. Client configuration
The Supabase Project URL and Publishable key are configured in `index.html`. The Publishable key is intended for browser use. Never use a Service Role key in frontend code.

## 5. Data behavior
- Guests continue using browser localStorage.
- Signed-in users use a per-user local cache plus the Supabase `user_data` row.
- On first sign-in to an empty cloud account, the app asks whether to import the current browser's guest records.
- Guest localStorage is not deleted by the import.
- User records are isolated by RLS.
