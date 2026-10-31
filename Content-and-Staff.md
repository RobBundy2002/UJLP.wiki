# Content and Staff

## Add or update a journal issue

1. Place the approved PDF in `public/ArticlePDFs/`. Use a clear filename and confirm publication permission.
2. Update the issue entry in `src/Data/journalData.js`: identifier, label, publication date, volume, number, PDF path, and overview.
3. Add or update its article metadata, including article number, page range, author route, research area, and article route.
4. Add the corresponding article view in `src/ArticlePages/` and its route in `src/App.js` when needed. The existing article pages show the reader/PDF pattern.
5. If providing an online reader, review extracted text and footnotes against the original PDF. See `scripts/extract-article-text.py` and `src/Data/articleTexts/`; extraction is not a substitute for proofreading.
6. Run validation, unit tests, a production build, and the reader browser checks.

```bash
npm run validate
npm test
npm run build
npm run test:reading
```

Issue landing pages default to the original PDF and also offer online reading. Check the issue download, article links, footnotes, and mobile layout before deploying.

The validation script checks metadata and PDF references. It does not guarantee editorial accuracy or publication clearance.

## Staff records and roles

`src/Data/staffData.js` holds the intake staff list, portrait mapping, generated profile links, and team-member count. Some leadership and legacy bios also have dedicated entries in `src/GeneralPages/About.js` and `src/Bios/`.

Keep people in their correct role groups and alphabetize within each group by last name. Update the shared staff record rather than inventing a separate profile URL where an existing one is available. If adding or removing people, check the displayed team count and navigation to their bios.

## Add a headshot

1. Save the image under `src/ProfilePictures/` with a readable name such as `first-last.jpg`.
2. Import it in `src/Data/staffData.js` and add it to `staffPortraits` using the member's existing ID.
3. Check both the About-page staff card and `/author/member-id`.
4. Preserve the standard card size. If framing needs adjustment, review `src/Components/Portrait.js` and `src/Data/portraitFraming.json` rather than stretching the photo.

A missing headshot uses `ProfilePlaceholder.svg`, the generic person silhouette. Do not replace it with a “coming soon” card.

## Preserve visual history

```bash
npm run build
npm run screenshots
```

This refreshes documentation screenshots and writes a dated snapshot with source provenance. Backend reads use empty fixtures so screenshots do not include private member data. See [visual history](https://github.com/RobBundy2002/UJLP/blob/main/docs/HISTORY_CHANGELOG.md).
