# DifferApps project memory

## What this repository is

- This is the public DifferApps website, served as a static site on Firebase Hosting.
- The Firebase project is `differapps-site`; the hosting root is the repository root (`.`).
- There is no build step, package manager, or application framework. Pages are standalone HTML files with inline CSS, plus image and text assets.
- `index.html` is the main studio landing page. Product, support, privacy, terms, and account-deletion pages live beside it. `offline_game/` is a small nested static page.

## Editing conventions

- Preserve the lightweight static architecture unless the task explicitly calls for a larger change.
- Follow the visual language of the page being edited; product pages intentionally have distinct themes.
- Keep pages responsive and accessible. Preserve semantic headings, useful image alt text, keyboard-usable controls, viewport metadata, and `prefers-reduced-motion` behavior where present.
- Use relative internal links. Firebase `cleanUrls` is enabled, so public navigation may omit `.html`; direct policy/support references may retain it when that matches nearby links.
- When adding, removing, or renaming public pages, update `sitemap.xml` and any affected links. Preserve or add Firebase redirects for renamed public URLs.
- Treat privacy policies, terms, deletion instructions, support details, prices, store availability, product counts, and subscription claims as user-facing facts. Do not invent or silently change them; keep related landing, support, privacy, and deletion pages consistent.
- Optimize new images for the web, use descriptive filenames and alt text, and avoid replacing original assets unless requested.

## Validation

- There is no automated test suite. After changes, inspect every affected page at desktop and mobile widths and follow changed links.
- Check HTML for malformed markup and review `git diff --check` plus `git diff` before finishing.
- For routing or hosting changes, validate `firebase.json` and preview with Firebase Hosting when the CLI is available.
- Do not deploy, publish, change Firebase projects, or alter live configuration unless the user explicitly asks.

## Repository hygiene

- Do not commit `.firebase/`, `.DS_Store`, or `firebase-debug.log`.
- Preserve unrelated work and untracked assets. Do not regenerate or delete image files without confirming they are obsolete.
- Keep changes focused and avoid introducing dependencies for tasks that plain HTML and CSS can handle.
