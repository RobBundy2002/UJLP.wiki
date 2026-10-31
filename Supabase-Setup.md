# Supabase Setup

Use the existing UJLP Supabase project for production. Do not create a replacement project to work around a missing table.

## Browser configuration

The site uses these existing names locally and in deployment:

- `REACT_APP_SUPABASE_URL`
- `REACT_APP_SUPABASE_ANON_KEY`
- `REACT_APP_ALUMNI_ADMIN_EMAILS`

They are public frontend configuration, even when provided through GitHub Actions secrets. Never use a service-role key in the browser. Keep SQL administration credentials and database passwords out of the Wiki, source files, and screenshots.

## Setup order

1. Follow the [alumni database setup](https://github.com/RobBundy2002/UJLP/blob/main/docs/alumni-database-setup.md). It defines the profile prerequisites and administrator checks.
2. Confirm server-side authorization matches the intended admin accounts. A frontend email allowlist alone does not grant safe database access.
3. Apply [community-features.sql](https://github.com/RobBundy2002/UJLP/blob/main/docs/community-features.sql).
4. Apply [community-storage.sql](https://github.com/RobBundy2002/UJLP/blob/main/docs/community-storage.sql).
5. Check the member and admin workflows described in the [community guide](https://github.com/RobBundy2002/UJLP/blob/main/docs/community-features.md).

The two community migrations were applied to the existing production project on October 31, 2026. Other environments require their own rollout. These scripts do not add administrators or replace existing directory policies.

## Community resources

| Resource | Purpose |
| --- | --- |
| `public.meeting_recaps` | Draft and published meeting materials |
| `public.alumni_affiliation_reviews` | Separate reviewed affiliation claims |
| `request_affiliation_review` | Submit the current user's claim |
| `review_alumni_affiliation` | Administrator approval/decline |
| `meeting-materials` | Private upload bucket |

Only admins may upload recap materials. Public file reads require an exact attachment path on a published recap. Keep the bucket private.

## Test permissions locally

```bash
npm run test:database
```

The runner creates temporary Postgres-compatible storage using PGlite. It checks migration reruns, self-approval prevention, review visibility, admin-only recap writes/uploads, and published attachment access. It does not connect to production or apply live migrations.

The runner models the legacy auth/profile/storage prerequisites. Passing it does not establish that every policy in an existing production database matches the model.

## Missing table / schema cache error

Confirm that the frontend points to the intended project and that migrations were applied there. After successful schema changes, an administrator can request a cache refresh in Supabase's SQL editor:

```sql
NOTIFY pgrst, 'reload schema';
```

Reloading the cache cannot create a missing table. Diagnose permissions as well if the table exists but requests still fail.
