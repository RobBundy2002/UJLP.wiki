# Getting Started

## Requirements

- Git and access to the UJLP repository.
- Node.js **22.13 or newer**. GitHub Actions currently uses Node 22.
- npm, included with Node.js.

## Start the site

```bash
git clone git@github.com:RobBundy2002/UJLP.git
cd UJLP
npm ci
npm start
```

Open **http://localhost:3000**. The development server uses Vite. Restart it after changing local environment variables or replacing the build tooling.

Use `npm ci` for a clean installation from the committed lockfile. Use `npm install` when intentionally changing dependencies, and review both `package.json` and `package-lock.json` afterward.

## Supabase configuration

For real authentication and persistence, create a local `.env.local` containing your project's browser configuration:

```dotenv
REACT_APP_SUPABASE_URL=https://your-project.supabase.co
REACT_APP_SUPABASE_ANON_KEY=your-public-publishable-or-anon-key
REACT_APP_ALUMNI_ADMIN_EMAILS=admin@example.com
```

These values are compiled into the frontend. Never put a Supabase service-role key, database password, or private credential in a `REACT_APP_*` variable. Local environment files are ignored by Git.

The email list controls admin UI visibility; Supabase must independently authorize administrators. See [Supabase Setup](Supabase-Setup).

Without Supabase configuration, some member features use local browser preview data. Preview changes do not update the production database; affiliation verification is disabled in preview mode.

## Check a change

```bash
npm run validate
npm test
npm run build
```

For browser checks, install Chromium once:

```bash
npx playwright install chromium
npm run test:reading
npm run test:community
npm run test:accessibility
```

Build before running the reader or accessibility checks. The community test creates its own isolated temporary build with synthetic backend fixtures.

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm start` | Development server on port 3000 |
| `npm test` | Vitest unit tests |
| `npm run build` | Production files in `build/` |
| `npm run test:database` | Local database permission tests |
| `npm run docs:generate` | Refresh the generated repository reference |
| `npm run docs:check` | Check documentation freshness |
| `npm run screenshots` | Capture documentation screenshots after building |

See the [generated reference](https://github.com/RobBundy2002/UJLP/blob/main/docs/REPOSITORY_REFERENCE.md) for the complete command list.
