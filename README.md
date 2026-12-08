# ThreadVault — legal pages

Static pages for the ThreadVault Chrome extension, served with GitHub Pages:

- https://baehyunmin.github.io/threadvault-docs/ — index (links below)
- https://baehyunmin.github.io/threadvault-docs/privacy-policy.html
- https://baehyunmin.github.io/threadvault-docs/terms.html
- https://baehyunmin.github.io/threadvault-docs/refund-policy.html

## Where these files come from

Source of these files: `docs/` in the private `threadvault` repository.
Edit them there first, then copy them here.

## Publishing

GitHub Pages for this repository is published from the **`gh-pages`** branch, `/` root
(enabled 2026-12-08). `main` holds the same content.

Because the Pages site follows `gh-pages`, push to **both branches** whenever a page changes:

```bash
git add -A && git commit -m "..."
git push origin main
git push origin main:gh-pages
```

To publish from `main` instead, the repository owner can change one setting:
Settings → Pages → Source: *Deploy from a branch* → Branch `main`, folder `/`.
