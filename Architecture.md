# Architecture

## Stack

| Layer | Technology |
| --- | --- |
| UI | React 19 |
| Navigation | React Router |
| Development and build | Vite |
| Unit tests | Vitest |
| Browser checks | Playwright and Axe |
| Hosting | GitHub Pages |
| Authentication and member data | Supabase Auth and Postgres |
| Meeting attachments | Private Supabase Storage bucket |
| Delivery and maintenance | GitHub Actions |

## Source layout

| Location | Responsibility |
| --- | --- |
| `index.html` | HTML entry point, metadata, and route recovery |
| `src/index.js` | React root |
| `src/App.js` | Routes, shared application shell, and navigation |
| `src/GeneralPages/` | Public pages and member-network screens |
| `src/Components/` | Shared UI, readers, portraits, and recap tools |
| `src/Bios/` | Author and staff profile views |
| `src/Data/` | Journal metadata, staff records, and portrait framing |
| `src/Services/` | Supabase API requests and session handling |
| `src/Styling/` | Shared and page-specific styles |
| `public/ArticlePDFs/` | Downloadable journal PDFs |
| `docs/` | Versioned guides, migrations, and visual history |
| `scripts/` | Validation, browser tests, screenshots, and automation |
| `.github/workflows/` | CI, deployment, release, and maintenance workflows |

## Two content paths

**Repository-managed content:** journal metadata, article text, staff information, static images, and PDFs. These require a source change and deployment.

**Database-managed content:** member profiles, meeting recaps, and related network records. Supported admin tools save directly to Supabase; they do not require a website deployment for each edit.

## Authorization

Frontend controls make the interface convenient. Database Row Level Security and checked functions enforce access. A profile's self-reported role or affiliation does not grant administrator privileges or a verified badge.

Meeting files are stored privately. Public access requires the file to be explicitly attached to a published recap. Downloads use short-lived signed URLs.

## Build compatibility

Vite preserves the `build/` output directory, the existing `REACT_APP_*` configuration names, and public assets such as `CNAME`, `404.html`, and PDFs. Asset filenames preserve the original name before the first dot because portrait crop settings depend on that convention. Review staff photos if changing asset output names.
