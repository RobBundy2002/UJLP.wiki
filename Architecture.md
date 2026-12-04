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

## Detailed diagram guide

These diagrams describe the implementation in the repository as reviewed October 31, 2026. Database diagrams show the documented schema and migrations, not a fresh export of every production policy.

- [Data Architecture](Data-Architecture): tables, relationships, content ownership, and attachment metadata.
- [Authentication and Workflows](Authentication-and-Workflows): sessions, profile creation, verification, uploads, and public downloads.
- [Delivery Architecture](Delivery-Architecture): pull requests, production deployment, visual checks, and route recovery.

## 1. System context

```mermaid
flowchart LR
    Visitor[Public reader]
    Member[Signed-in member]
    Admin[Authorized administrator]
    Maintainer[Repository maintainer]
    Site[UJLP React application]
    Pages[GitHub Pages static hosting]
    Backend[Supabase managed services]
    Repo[GitHub source repository]
    Actions[GitHub Actions]
    Wiki[GitHub Wiki]
    Visitor -->|Reads journal and public announcements| Site
    Member -->|Profile and network interactions| Site
    Admin -->|Recaps and affiliation review| Site
    Pages -->|Delivers HTML, JS, CSS, images, PDFs| Site
    Site -->|HTTPS requests from browser| Backend
    Maintainer -->|Source changes| Repo
    Repo -->|Workflow events| Actions
    Actions -->|Built static artifact| Pages
    Maintainer -->|Separate documentation publishing| Wiki
```

The application is a browser-based client backed by managed services. There is no custom UJLP application server, server-side rendering process, or serverless API layer in this repository. GitHub Pages delivers static files; dynamic reads and writes go directly from the browser to Supabase.

## 2. Runtime containers and trust boundaries

```mermaid
flowchart TB
    subgraph Browser[User browser - untrusted client]
        UI[React pages and shared components]
        Router[React Router]
        API[Service modules using fetch]
        Session[localStorage session and preview data]
        Static[Bundled journal and staff metadata]
        Router --> UI
        UI --> API
        UI --> Static
        API <--> Session
    end
    subgraph Hosting[Static delivery]
        Pages[GitHub Pages]
        Assets[HTML / JS / CSS / images / PDFs]
        Pages --> Assets
    end
    subgraph Supabase[Supabase - authorization boundary]
        Auth[Auth API]
        Rest[PostgREST API]
        RPC[Checked database functions]
        DB[(Postgres tables with RLS)]
        Storage[Storage API and object policies]
        Bucket[(Private meeting-materials bucket)]
        Rest --> DB
        Rest --> RPC
        RPC --> DB
        Storage --> DB
        Storage --> Bucket
    end
    Assets --> UI
    API -->|Sign in and sign up| Auth
    API -->|Public key plus user bearer token when signed in| Rest
    API -->|Upload and signed URL requests| Storage
```

The public browser configuration is not a secret boundary. Hiding an admin button or checking an email in JavaScript is not sufficient authorization. The database and Storage policies must independently approve the request. Auth validates sign-in; PostgREST and Storage apply the request's role and identity to their permission checks.

## 3. Frontend components and service responsibilities

```mermaid
flowchart TB
    Entry[index.html and src/index.js] --> App[App.js shell and route definitions]
    App --> Journal[Journal / IssueEdition / article pages]
    App --> Staff[About / StaffProfile / dedicated bios]
    App --> Network[AlumniDirectory / AlumniProfile / AlumniSignIn]
    App --> Announcements[Announcements]
    Announcements --> Archive[MeetingArchive]
    Archive --> Editor[MeetingRecapEditor]
    Network --> Verification[AffiliationVerification]
    Journal --> Book[IssueBook and My Bookshelf]
    Journal --> Metadata[journalData and articleTexts]
    Book --> ReadingStorage[Browser reading state]
    Book --> JournalAPI[journalCommunity - follows and discussion]
    Network --> Bluebook[Bluebook Reference in Resources]
    Staff --> StaffData[staffData / ProfilePictures / portraitFraming]
    Network --> AlumniAPI[alumniApi - auth, sessions, profiles]
    Network --> PortalAPI[alumniPortalApi - feed, tasks, calendar]
    Announcements --> PortalAPI
    Verification --> CommunityAPI[communityApi - recaps, reviews, uploads]
    Archive --> CommunityAPI
    Editor --> CommunityAPI
    AlumniAPI --> SupabaseAPI[Supabase HTTPS endpoints]
    PortalAPI --> SupabaseAPI
    CommunityAPI --> SupabaseAPI
    JournalAPI --> SupabaseAPI
```

| Module | Responsibility | Important boundary |
| --- | --- | --- |
| `alumniApi.js` | Sign-in/up/out, session expiry, profile normalization, profile CRUD | Backend controls identity and profile access |
| `alumniPortalApi.js` | Feed, comments, likes, tasks, calendar, announcements | Some optional social collections tolerate missing reads; core fetches can still fail |
| `communityApi.js` | Recaps, affiliation RPCs, accepted file checks, upload/signing | RLS and Storage decide actual permission |
| `App.js` | Routes, navigation, session-driven shell and notifications | UI state does not grant backend permissions |

Portal content is fetched in batches with concurrent REST requests. The code does not establish a realtime subscription or a background synchronization worker. Returned rows are normalized into the UI's object shapes.

## Implementation references

[App shell](https://github.com/RobBundy2002/UJLP/blob/main/src/App.js) · [Service modules](https://github.com/RobBundy2002/UJLP/tree/main/src/Services) · [Vite configuration](https://github.com/RobBundy2002/UJLP/blob/main/vite.config.mjs)

See [Journal reader and UJLP Network](Journal-Reader-and-UJLP-Network) for the reader and member portal flows.
