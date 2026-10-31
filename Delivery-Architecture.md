# Delivery Architecture

Application deployment, database rollout, Wiki publication, and maintenance are separate processes. The diagrams below show those boundaries explicitly.

## 1. Pull-request validation and production delivery

```mermaid
flowchart TB
    PR[Pull request targeting main] --> CI[CI: content validation, unit tests, build]
    PR --> Checks[Repository checks]
    Checks --> SQL[Temporary database permission tests]
    Checks --> Browser[Reader and community browser tests]
    Checks --> A11y[Accessibility report]
    Checks --> Docs[Generated documentation freshness]
    Checks --> Secrets[Redacted secret scan]
    PR --> Visual[Visual review artifacts]
    Review[Maintainer reviews checks and changes] --> Main[Commit reaches main]
    Main --> MainChecks[CI and repository checks run again]
    Main --> DeployBuild[Deployment build job]
    DeployBuild --> Install[npm ci]
    Install --> Validate[Content, unit, and database checks]
    Validate --> Build[Vite production build with browser configuration]
    Build --> Artifact[Upload build directory as Pages artifact]
    Artifact --> Deploy[Deploy to github-pages environment]
    Deploy --> Site[Public website]
    Deploy --> Health[Successful workflow triggers live-site health check]
    Main --> History[Dated visual-history artifact]
    Main --> Release[Release Please evaluates release notes]
    CI -. Review evidence .-> Review
    Checks -. Review evidence .-> Review
    Visual -. Review evidence .-> Review
```

PR workflows provide review evidence; branch protection determines whether checks are mandatory. The diagrams do not imply this repository has every check configured as a required merge gate.

A direct push to `main` can start deployment and other checks in parallel. The deployment workflow itself gates its build on content validation, unit tests, and database tests; it does **not** wait for the separate browser/accessibility/secret/visual workflows. Treat a deployment success and all-checks success as different outcomes.

## 2. Visual comparison pipeline

```mermaid
sequenceDiagram
    participant Event as PR event
    participant Runner as Read-only Actions job
    participant Head as Proposed source
    participant Base as PR base source
    participant Capture as Shared screenshot script and Chromium
    participant Output as Workflow summary and artifact
    Event->>Runner: Start visual review
    Runner->>Head: Install locked dependencies and build
    Runner->>Capture: Capture proposed pages
    Capture-->>Runner: After PNGs
    Runner->>Base: Checkout base SHA, install, build
    Runner->>Capture: Capture base using same screenshot rules
    Capture-->>Runner: Before PNGs
    Runner->>Runner: Pixel comparison with shared thresholds
    Runner->>Output: Before, after, highlighted diffs, percentage table
```

Captures cover selected desktop/mobile public routes, use reduced motion, and replace REST reads with empty fixtures. They do not expose actual member records. The base commit is the comparison baseline; there is no autonomous bot approving changed designs or rewriting the baseline.

Artifacts are retained for their configured retention period; history artifacts are not permanent backups. A pixel percentage measures image differences, not usability or accessibility.

## 3. GitHub Pages deep-link recovery

```mermaid
sequenceDiagram
    actor Reader
    participant Browser
    participant Pages as GitHub Pages
    participant Recovery as public/404.html
    participant HTML as Root index.html
    participant Router as React Router
    Reader->>Browser: Open a direct issue or journal URL
    Browser->>Pages: GET deep route
    Pages-->>Browser: 404 recovery document
    Browser->>Recovery: Execute route-preservation script
    Recovery->>Browser: Save pathname, query, hash in sessionStorage
    Recovery->>Pages: Navigate to root
    Pages-->>Browser: Root HTML and application assets
    Browser->>HTML: Restore original URL with history API
    HTML->>Router: Start React application
    Router-->>Reader: Render intended page
```

The initial 404 status is expected for this static-hosting recovery path. The live-site check requires recovery to the intended route and recognizable rendered content; merely accepting any 404 would hide real failures. Existing hash-style links are also normalized by the root HTML.

## 4. Independent publication paths

```mermaid
flowchart LR
    Source[Website source changes] --> Git[Main source repository]
    Git --> Actions[Actions and Vite]
    Actions --> Pages[Static website deployment]
    SQL[Reviewed SQL migration] --> Editor[Supabase administration]
    Editor --> DB[Database schema and policies]
    Admin[Approved admin content] --> UI[Site admin editor]
    UI --> Data[Supabase rows and files]
    WikiEdit[Handbook edit] --> WikiGit[Separate wiki Git repository]
    WikiGit --> Wiki[GitHub Wiki pages]
    DocsGen[docs:generate] --> Ref[Versioned repository reference]
    Ref --> Git
```

Changing JavaScript does not execute SQL. Editing a Wiki page does not publish the website. Saving a recap does not create a Git commit. Generating the repository reference does not synchronize the Wiki automatically.

## 5. Maintenance and failure reporting

- The deployed-site workflow runs after successful deployment, daily, or manually. It checks rendered pages, recap availability, and an issue PDF signature; it does not roll back automatically.
- Weekly maintenance collects outdated dependencies, npm audit results, documentation freshness, database-test results, broken links, and latest main-workflow failures into one open bot-owned issue.
- Release Please prepares a release PR; accepting that PR is a separate decision. Its default `GITHUB_TOKEN` does not trigger subsequent workflows from bot-created events.
- Production migrations remain an explicit administrative rollout. Local PGlite tests model prerequisite schemas and cannot certify every legacy production policy.
- Wiki edits use a separate Git history. Review its pages when implementation changes; no automatic synchronization job is configured.

## Sources

[Workflow definitions](https://github.com/RobBundy2002/UJLP/tree/main/.github/workflows) · [Visual capture and comparison](https://github.com/RobBundy2002/UJLP/blob/main/scripts/automation/visual.cjs) · [Live-site checks](https://github.com/RobBundy2002/UJLP/blob/main/scripts/automation/smoke.cjs) · [Route recovery](https://github.com/RobBundy2002/UJLP/blob/main/public/404.html)
