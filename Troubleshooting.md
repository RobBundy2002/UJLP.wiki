# Troubleshooting

## `git push` rejected: fetch first

The remote branch has commits your local branch does not contain. Inspect the branch state before integrating changes:

```bash
git status
git fetch origin
git log --oneline --left-right main...origin/main
```

With a clean working tree, integrate the remote branch using your chosen merge/rebase workflow, resolve conflicts, and rerun checks. Do not force-push over other contributors' work. `git add` stages files; it does not create a commit.

## `remote unpack failed` / `inflate returned -5`

This indicates a Git pack/unpacking problem, not a React vulnerability. First inspect local object integrity:

```bash
git fsck --full
```

If no corrupt or missing objects are reported, a one-off retry with a different upload pack may help:

```bash
git -c core.compression=0 -c pack.threads=1 push --no-thin origin main
```

This disables compression only for that command. It is a workaround, not a diagnosis or a requirement for every future push. A normal `git push` is still the default. Investigate recurring failures rather than repeatedly changing repository history.

## `command not found: compdef`

This is a zsh completion/startup issue, separate from Git. A completion script may run before zsh's completion system is initialized. Inspect shell startup configuration and the tool that generated the completion script; avoid editing repository files to repair it.

## Playwright cannot find its browser

```bash
npx playwright install chromium
```

On Linux CI, the workflows install Chromium with operating-system dependencies. Repeat browser installation after a Playwright update.

## Recaps cannot load / missing schema cache table

See [Supabase Setup](Supabase-Setup). Check the project configuration, actual tables, migrations, and RLS. Refreshing the schema cache alone does not create tables.

## Upload is rejected

Confirm that the user is authorized by the backend, the recap draft has been saved, the extension is supported, the file is nonempty, and the file fits both the 50 MiB application limit and the Supabase project limit. A hidden button or frontend admin email entry cannot override RLS.

## Changes do not appear on the live site

Check whether the change is committed and pushed, whether **Build and Deploy UJLP** succeeded, and whether the browser is displaying the intended domain. Local file edits and `npm run build` do not deploy. Admin saves to Supabase follow a different path from repository-managed content.

## A staff image is missing or cropped incorrectly

Confirm the image import and member ID in `src/Data/staffData.js`, then inspect both the staff card and biography. Check `portraitFraming.json` and the asset naming convention before changing frame dimensions. See [Content and Staff](Content-and-Staff).

## Need to report a failure?

Include the page route, steps to reproduce, expected behavior, actual behavior, and relevant workflow run link. Remove credentials, signed download URLs, and private member information from logs and screenshots.
