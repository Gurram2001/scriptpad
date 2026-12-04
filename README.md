# Scriptpad
Static site, no build step. Scripts live in the browser; optional cloud sync via Supabase.
Files: `index.html` (page), `styles.css`, `app.js`, `config.js` (sync settings), `sw.js` (offline), `manifest.webmanifest`.

## Deploy
GitHub Pages / Netlify / Cloudflare Pages: publish this folder as-is (build command empty, publish directory `.`).
Updates reach installed copies automatically: the service worker fetches the network first and only falls back to its cache offline. No version number to bump.

## Writing helpers
Character cues autocomplete: focus an empty cue to see the cast (likely next speaker first), type a few letters to narrow, near-misspellings are matched, names introduced in CAPS in action lines are offered too. Tab or tap completes; arrows + Enter pick; Esc closes; plain Enter keeps whatever you typed.
Scene headings autocomplete in steps: INT./EXT., then a location you already used (typos matched), then time of day (your past times for that location first).

## Export & import
menu > Export / import: Fountain (default view), Final Draft (.fdx, with title page), PDF (screenplay format), Backup all (JSON). Import accepts Fountain text, .fdx content and backups. (CONT'D) is added automatically in the editor, Fountain and PDF; the .fdx leaves it to Final Draft. FDX import rejects files with DOCTYPE/entities and anything over 2 MB. Final Draft itself was not available for testing: files are validated as well-formed XML and round-trip tested; Highland and Fade In also open .fdx.

## Screenplay format (PDF button)
US Letter, Courier 12pt, 6 lines per inch, 54 lines per page. Margins: left 1.5in, right 1.0in, top and bottom 1.0in. Indents from the page edge: scene/action 1.5in, dialogue 2.5in, parenthetical 3.1in (wrapped lines hang one character), character cue 3.7in, transition flush right at 7.5in. Blank lines before: scene heading 2, action 1, character 1, transition 1, second dialogue paragraph 1, dialogue/parenthetical under a cue 0. Page numbers top right ("2.") from the second script page; title page unnumbered. A scene heading or cue is never left at the bottom of a page; split paragraphs keep at least 2 lines on each page; split speeches get (MORE) and NAME (CONT'D).
The Print button (browser print / Save as PDF) follows the same margins and indents, but browsers number a title page as page 1, so use the PDF button when exact page numbers matter.

## Cloud sync (optional)
1. supabase.com > New project. 2. SQL Editor > run `supabase.sql`.
3. Project Settings > API: put the Project URL and `anon` key in `config.js` (the anon key is public by design; never commit a `service_role` key).
4. Authentication > Email provider; for personal use you may turn off "Confirm email". Set Site URL to your deployed address.
5. Redeploy, then menu > Cloud sync > Create account. Sign in the same way on other devices.
Notes: last edit wins per script, so use "Save version" before big rewrites. Free Supabase projects pause after a week of inactivity (resume from the dashboard). Keep using Backup all.
Use a separate Supabase project for branch previews, and do not merge a preview's `config.js` into `main`.
The Content-Security-Policy (meta tag in `index.html`, also in `_headers`) allows `*.supabase.co`; edit both if you use a custom Supabase domain.

## Tests (148 checks, real browser)
`pip install playwright pypdf && playwright install chromium`
`python -m http.server 8765 &` then `python tests/suite.py`. GitHub Actions runs it on every push.

## Protect main (GitHub)
Settings > Branches > Add rule for `main`: require a pull request, require the "tests" status check, block force pushes.

## Single-file preview
`python scripts/inline.py > single.html`

## Security notes
Built in: strict Content-Security-Policy (own files + `*.supabase.co` only), no third-party scripts or fonts, all text inserted as plain text, every imported/restored/synced/saved script is validated and size-limited, HTTPS-only Supabase address, sign-out revokes the server session, database rows private per account (Row Level Security) with no access for signed-out visitors, CI with read-only permissions and monthly Dependabot updates.
Known limits: the sign-in token is kept in browser storage (standard for web apps; the CSP is what protects it), so use a device you trust. Scripts on your device are not encrypted. GitHub Pages cannot send HTTP headers, so there the CSP comes from the meta tag only (no clickjacking protection); Netlify/Cloudflare also apply `_headers`.
In Supabase: Authentication > Providers > Email: keep "Confirm email" on for anything beyond personal testing, set a minimum password length of 8+, and never put the `service_role` key anywhere in this repo. `tests/` and `scripts/` are served publicly with the site (they hold no secrets).
