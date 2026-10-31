# Authentication and Workflows

These diagrams show production mode with Supabase configured. They deliberately separate client convenience checks from server authorization.

## 1. Sign-in and session lifecycle

```mermaid
sequenceDiagram
    actor Member
    participant Form as AlumniSignIn
    participant API as alumniApi
    participant Auth as Supabase Auth
    participant Store as Browser localStorage
    participant App as App shell
    Member->>Form: Submit email and password
    Form->>API: signInAlumni
    API->>Auth: POST token endpoint, password grant
    alt Credentials accepted
        Auth-->>API: User session and token expiry
        API->>API: Add application session expiry
        API->>Store: Save session
        API->>App: Dispatch session-change event
        App->>API: Read valid stored session
        API-->>App: Session or null
        App-->>Member: Signed-in navigation and profile state
    else Sign-in rejected
        Auth-->>API: Error response
        API-->>Form: Error
        Form-->>Member: Display error
    end
```

The application stores the session in localStorage and limits it using the earlier applicable token/application expiry. The application session cap is one hour. Reads clear expired sessions, and the shell updates its state as the session expires. This is not a server-side session store or an HTTP-only cookie implementation; client-side script can access localStorage. Sign-out calls the Auth logout endpoint in configured mode and clears local session state.

Email-confirmation sign-up is a separate branch: Supabase may return no session until confirmation. The frontend must not assume account creation means the user is already signed in.

## 2. Profile creation versus editing

```mermaid
sequenceDiagram
    actor Member
    participant Editor as AlumniProfile
    participant API as alumniApi
    participant Rest as PostgREST
    participant DB as Postgres authorization
    Member->>Editor: Save profile
    Editor->>API: Profile data and session
    alt New own profile and non-admin
        API->>Rest: RPC create_alumni_profile with invite code
        Rest->>DB: Check identity and invite rules
        DB-->>Rest: Created row or rejection
    else Existing profile edit
        API->>Rest: PATCH alumni_profiles by ID or user ID
        Rest->>DB: Apply grants and RLS
        DB-->>Rest: Updated row or no permitted update
    end
    Rest-->>API: Result
    API->>API: Normalize database fields
    API-->>Editor: Saved profile or actionable error
    Editor-->>Member: Refresh displayed state
```

The frontend blocks obvious attempts to edit another user without admin UI permission. The backend must enforce owner/admin access independently. If a profile exists but RLS blocks the update, the API reports that condition rather than silently claiming success.

## 3. Affiliation review state machine

```mermaid
stateDiagram-v2
    [*] --> NoClaim
    NoClaim --> Pending: Member requests valid affiliation
    Pending --> Verified: Administrator confirms
    Pending --> Declined: Administrator declines
    Verified --> Declined: Administrator revokes
    Verified --> Pending: Member submits a claim again
    Declined --> Pending: Member requests review again
    Pending --> Pending: Member resubmits affiliation
```

The `request_affiliation_review` function always targets `auth.uid()`, checks for an existing profile, and upserts the claim as pending. It clears old review metadata. `review_alumni_affiliation` checks the backend admin function before setting verified or declined. Regular users have no direct write grant to the review table.

Read access is also restricted: owners and admins can read their permitted review rows; other authenticated users can read verified claims associated with visible profiles. Pending/declined claims and hidden profiles do not become generally visible because the UI knows their IDs.

## 4. Upload, attach, and publish

```mermaid
sequenceDiagram
    actor Admin
    participant Editor as MeetingRecapEditor
    participant API as communityApi
    participant DB as PostgREST and recap RLS
    participant Storage as Storage API and policies
    Admin->>Editor: Enter title, date, summary
    Editor->>API: Save draft
    API->>DB: INSERT unpublished recap
    DB-->>Editor: Saved row including recap UUID
    Admin->>Editor: Choose category and file
    Editor->>API: Upload using recap UUID
    API->>API: Validate extension, size, nonempty file
    API->>Storage: POST unique object path
    Storage->>Storage: Check admin and existing recap folder
    Storage-->>API: Upload success
    API-->>Editor: Attachment metadata
    Note over Editor,Storage: File exists privately, metadata is not saved yet
    Admin->>Editor: Save recap
    Editor->>DB: PATCH uploaded_files metadata
    Admin->>Editor: Check publish and save
    Editor->>DB: PATCH published=true with attachments
    Note over DB,Storage: Exact attached paths now qualify for public reads
```

A draft is required before uploading so the path can be tied to an existing recap. Uploads use unique names and do not overwrite existing objects. The configured file maximum is 50 MiB; the project-wide Storage limit can be lower. Files are not embedded in Git or bundled into the application build.

The editor and backend retain legacy recording/slides URL fields for compatibility, but the current editor offers file uploads for those materials. Related resource links must use HTTPS.

## 5. Public download authorization

```mermaid
flowchart TB
    Request[Visitor requests a file download] --> Sign[POST Storage signing endpoint]
    Sign --> Bucket{Correct private bucket?}
    Bucket -->|No| Deny[Reject request]
    Bucket -->|Yes| Published{Published recap matches first path folder?}
    Published -->|No| Deny
    Published -->|Yes| Attached{Exact path appears in uploaded_files?}
    Attached -->|No| Deny
    Attached -->|Yes| URL[Issue signed URL valid for 300 seconds]
    URL --> Client[Client checks HTTPS and expected origin]
    Client --> Download[Browser downloads file]
```

This diagram shows the **public** path; administrators have a separate read policy. Unpublishing or detaching removes eligibility for newly issued public download links. Previously issued links can work until their five-minute expiry. Signing and attachment operations are permission-sensitive server requests, not a browser-only access decision.

## 6. Error boundaries and preview behavior

| Situation | Current behavior |
| --- | --- |
| Invalid file or resource URL | Client rejects before request |
| Server rejects identity/permission | API surfaces an error; UI does not treat it as success |
| Upload succeeds, metadata save fails | File remains private and unattached |
| Supabase configured but recap read fails | Archive displays unavailable/error state |
| Supabase not configured | Selected local preview features use browser storage |
| Verification requested in preview | Rejected; trusted badges require the backend |

## Sources

[Session and profile service](https://github.com/RobBundy2002/UJLP/blob/main/src/Services/alumniApi.js) · [Community service](https://github.com/RobBundy2002/UJLP/blob/main/src/Services/communityApi.js) · [Recap editor](https://github.com/RobBundy2002/UJLP/blob/main/src/Components/MeetingRecapEditor.js) · [Verification functions](https://github.com/RobBundy2002/UJLP/blob/main/docs/community-features.sql)
