# williemaize.com

One static page that replaces the Linktree (linktr.ee/williemaize). No build step, no scripts, no trackers.

- `index.html`: the whole page (maize #FFCB05 and blue #00274C, light and dark mode).
- `CNAME`: custom domain for GitHub Pages.

## Hosting (GitHub Pages)

DNS at Spaceship: only add web records. **Never change MX, SPF, DKIM or DMARC**; business@williemaize.com runs on Spacemail.

- `A @` → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- `AAAA @` → 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
- `CNAME www` → godot107.github.io

Then in the repo: Settings → Pages → custom domain williemaize.com → Enforce HTTPS.
