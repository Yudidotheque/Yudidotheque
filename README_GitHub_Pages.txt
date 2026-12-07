Yudidothèque — GitHub Pages deployment package

UPLOAD LOCATION
Extract this ZIP and upload the CONTENTS directly to the root of the GitHub repository `becca` (or to the exact folder selected under Settings > Pages). Do not upload the outer ZIP or nest these files inside another folder.

The package's index.html is a self-contained copy of the standalone site. The snow-fox emblem is embedded as data in the HTML, so the hero and About images do not depend on a relative assets path. The assets folder is also included as the original project artwork for backup/future editing.

FILES
- index.html: GitHub Pages entry point
- assets/yudidotheque-emblem.png: original emblem artwork (backup/editing source)
- .nojekyll: prevents Jekyll from filtering project files

IMPORTANT DATA & PERMISSIONS
The current site stores entries in localStorage in each visitor's browser. It does not upload them to a shared database. That means records entered in a local HTML file or another browser/device will not automatically appear on the GitHub Pages URL. Export a JSON backup from the browser where the records currently exist, and keep it safe.

GitHub Pages is static hosting. It cannot enforce a secure administrator-only editing rule by itself. Hiding edit buttons is only a visual restriction, not real access control. To have public read-only access, administrator-only editing, and one shared archive on all devices, connect this front end to a backend with authentication and database-level permissions (for example Supabase Auth + Postgres Row Level Security). Do not put a database service-role secret in front-end code.
