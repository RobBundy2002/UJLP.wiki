# Data Architecture

The diagrams below distinguish actual foreign-key relationships from application conventions. They summarize schema documented in the repository; they are not a claim that every historical migration has been freshly audited in production.

## 1. Identity, profiles, and affiliation reviews

```mermaid
erDiagram
    AUTH_USERS ||--o| ALUMNI_PROFILES : owns
    ALUMNI_PROFILES ||--o| AFFILIATION_REVIEWS : requests
    AUTH_USERS o|--o{ AFFILIATION_REVIEWS : reviewed_by
    AUTH_USERS {
        uuid id PK
    }
    ALUMNI_PROFILES {
        uuid id PK
        uuid user_id FK,UK
        text full_name
        text profile_type
        text status
        text grad_school
        text law_school
        text current_org
        jsonb jobs
        boolean affiliated_with_ujlp
        boolean directory_visible
        timestamptz updated_at
    }
    AFFILIATION_REVIEWS {
        uuid user_id PK,FK
        text affiliation
        text status
        timestamptz requested_at
        timestamptz reviewed_at
        uuid reviewed_by FK
    }
```

`ALUMNI_PROFILES` represents `public.alumni_profiles`; `AFFILIATION_REVIEWS` represents `public.alumni_affiliation_reviews`. The diagram intentionally omits additional profile fields for readability.

- An auth user may have no profile yet; `user_id` is unique once a profile exists.
- A profile may have one current affiliation-review row, keyed by that user's ID.
- `reviewed_by` is nullable before review and after deletion of the reviewing auth user.
- Employment fields and `jobs` are self-reported profile data. They are not separate employer records or verified employer relationships.
- `affiliated_with_ujlp` does not substitute for a verified review row.
- Invite-code creation is a checked RPC workflow; the server's invite-code table is not exposed as a public lookup.

## 2. Member feed relationships

```mermaid
erDiagram
    AUTH_USERS o|--o{ FEED_POSTS : authors
    AUTH_USERS o|--o{ FEED_COMMENTS : authors
    FEED_POSTS ||--o{ FEED_COMMENTS : contains
    FEED_POSTS ||--o{ FEED_LIKES : receives
    AUTH_USERS ||--o{ FEED_LIKES : creates
    FEED_POSTS ||--o{ COMMENT_LIKES : references
    FEED_COMMENTS ||--o{ COMMENT_LIKES : receives
    AUTH_USERS ||--o{ COMMENT_LIKES : creates
    FEED_POSTS {
        uuid id PK
        uuid author_user_id FK
        text title
        text body
        text post_type
        boolean pinned
    }
    FEED_COMMENTS {
        uuid id PK
        uuid post_id FK
        uuid author_user_id FK
        text body
    }
    FEED_LIKES {
        uuid post_id PK,FK
        uuid user_id PK,FK
    }
    COMMENT_LIKES {
        uuid comment_id PK,FK
        uuid user_id PK,FK
        uuid post_id FK
    }
```

Feed tables use the `alumni_feed_` prefix in SQL. Posts and comments retain display names/photo keys as denormalized fields. Author references may become null; deleting a parent post cascades to its dependent comments and likes according to the documented foreign keys.

The comment-like schema stores both `comment_id` and `post_id`. The diagram shows those two foreign keys; it does not imply a composite constraint proving that the comment belongs to that post.

Other portal collections include `public_announcements` (public or portal audience), `alumni_weekly_tasks`, and the calendar collection requested by `alumniPortalApi.js`. Calendar rollout is part of legacy setup and is not created by the two community migrations.

## 3. Recap metadata and physical files

```mermaid
flowchart LR
    Recap[meeting_recaps row]
    Metadata[uploaded_files JSON array]
    Entry[Attachment metadata: path, name, kind, size]
    Object[storage.objects row]
    Bucket[Private meeting-materials bucket]
    Published[Published flag and exact path match]
    Recap --> Metadata
    Metadata --> Entry
    Entry -. Application path reference; no SQL foreign key .-> Object
    Object --> Bucket
    Recap --> Published
    Entry --> Published
    Published --> Policy[Public read policy evaluation]
```

Each upload is placed under a path beginning with the recap UUID, followed by a generated unique file name. The object exists independently from the recap's JSON attachment list. There is **no normalized attachment table or foreign key** that automatically deletes a file when JSON metadata changes.

Consequences:

1. Uploading and saving attachment metadata are separate operations, not a single transaction.
2. A successful upload can remain unattached if saving fails or the editor is canceled.
3. Unattached files remain private under the current policies.
4. Removing metadata detaches a file; physical cleanup is a separate administrative operation.

## 4. Content ownership and persistence

```mermaid
flowchart TB
    Change[Content change] --> Kind{Where is the authoritative source?}
    Kind -->|Journal, article text, staff, PDFs| Git[Source repository]
    Git --> Build[Vite build and Pages deployment]
    Build --> Static[Public static content]
    Kind -->|Profiles, feed, recaps, reviews| DB[Supabase tables and policies]
    DB --> Fetch[Browser request and UI refresh]
    Kind -->|Meeting file bytes| Objects[Supabase Storage]
    Objects --> Meta[Recap metadata attaches the path]
    Kind -->|Unconfigured local preview| Local[Browser localStorage only]
```

Local preview is not a shared backend and does not synchronize to production. The Wiki is another separate Git repository; editing a Wiki page does not deploy application code.

## Sources

[Legacy profile and portal schema](https://github.com/RobBundy2002/UJLP/blob/main/docs/alumni-database-setup.md) · [Community tables and review functions](https://github.com/RobBundy2002/UJLP/blob/main/docs/community-features.sql) · [Storage policies](https://github.com/RobBundy2002/UJLP/blob/main/docs/community-storage.sql)
