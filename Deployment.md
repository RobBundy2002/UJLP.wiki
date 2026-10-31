# Deployment

## Production path

The website is hosted on GitHub Pages at **https://ujlawandpolitics.org**. The repository's Pages source should be **GitHub Actions**.

A push to `main` triggers the **Build and Deploy UJLP** workflow:

1. Install dependencies using `npm ci`.
2. Validate journal content.
3. Run unit tests and database permission tests.
4. Build the application with production browser configuration.
5. Upload `build/` as the Pages artifact.
6. Deploy that artifact to the `github-pages` environment.

Pull-request checks do not deploy the site. A local `npm run build` also does not publish anything.

## Before publishing

```bash
npm run validate
npm test
npm run test:database
npm run build
npm run test:reading
npm run test:community
npm run test:accessibility
npm run docs:check
```

Review screenshot differences and any changed database permissions. Do not run live migrations automatically just because frontend code builds.

## Domain and routes

`public/CNAME` is copied into `build/CNAME` by Vite. Public PDFs and `public/404.html` are copied too.

GitHub Pages uses the 404 redirect page to recover React deep links. `index.html` restores the intended route. Check direct links such as `/journal`, `/announcements`, and issue pages after changing this mechanism.

## After deployment

Open [Actions](https://github.com/RobBundy2002/UJLP/actions) and inspect **Build and Deploy UJLP**, then **Deployed site health**. Check the real homepage, journal, issue landing page, PDF download, and announcements.

The health check also runs daily and can be started manually. It is read-only and does not roll back production automatically.

## Recover from a bad release

Identify the change and last working commit first. Prefer a reviewed revert commit or a targeted fix, followed by the normal deployment workflow. Database changes require separate assessment; reverting frontend code does not reverse a migration or restore deleted records.

Do not force-push `main` as a routine deployment repair.
