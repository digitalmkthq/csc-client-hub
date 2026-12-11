# CannaSiteCo client hub

Private client pages for Bathroom Window Inc. (CannaSiteCo), served by GitHub Pages.

- `proposals/<client>/` one folder per proposal
- `<client>/` one folder per client report; `index.html` is the latest month, `<month>-<year>/` (e.g. `november-2026/`) keeps each month. `dashboards/<client>/` and `<client>/YYYY-MM/` are redirect stubs.
- `<client>/months.json` lists archived months, newest first; the "Past reports" menu in each report reads it, so add the new month there each run. Snippet: client-reports/tools/months-nav.html (insert before `</body>` in the plain source).

Every client page is encrypted (AES-GCM, PBKDF2 key) and opens with a password, so this repo never holds readable client data. Plain sources are kept outside the repo.

Lock a page: `node tools/lock.mjs plain.html dashboards/<client>/index.html '<password>' '<Page title>'`
