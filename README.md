# kasbona-admin

The private admin page for the Kasbona panel. It is deliberately a separate site from the public panel at https://kasbona.github.io/ .

Live: https://mohamedgemymedia.github.io/kasbona-admin/

It asks for a GitHub personal access token with **Contents: Read and write** on `kasbona/kasbona.github.io`, keeps that token in the browser's localStorage only, and commits `kasbona/kasbona.github.io/data.json` through the GitHub contents API. The public panel reads that file, so a save there is what changes the live offers.

Safety: the owner, repo, path and branch are constants in the page, so it can only ever write that one file in that one repo. A Content-Security-Policy limits requests to `api.github.com` and the public site. The page is `noindex`, disallowed in `robots.txt`, and unlinked from the public panel.

Files: `index.html` (the page), `styles.css` (shared look for the card preview), the favicon set.
