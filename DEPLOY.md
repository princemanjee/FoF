# Friends of Fur — deploy notes

Static single-page site. `index.html` is self-contained (CSS, JS, fonts and all 13 photos are inlined), so nothing else needs to be served.

## Files in this bundle

| File | Purpose |
| --- | --- |
| `index.html` | The whole site, one file |
| `CNAME` | Tells GitHub Pages the custom domain is `friendsoffur.org` |
| `.nojekyll` | Skips Jekyll processing so nothing is rewritten |
| `.github/workflows/deploy.yml` | Publishes the repo root to Pages on every push to `main` |

## Repo setup (princemanjee/FoF)

1. Copy all four files to the root of `main` and push.
2. Settings → Pages → **Source: GitHub Actions**.
3. The workflow runs on push. First deploy takes a minute or two.
4. Settings → Pages → Custom domain: enter `friendsoffur.org` and save (the `CNAME` file does this too — the field should already show it).
5. Once DNS resolves, tick **Enforce HTTPS**. The certificate can take up to 24 hours to issue.

## DNS records

Apex domain `friendsoffur.org` — four A records and four AAAA records, all pointing at GitHub:

A records (host `@`):
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

AAAA records (host `@`):
```
2606:50c0:8000::153
2606:50c0:8001::153
2606:50c0:8002::153
2606:50c0:8003::153
```

`www` subdomain — one CNAME record:
```
host: www    value: princemanjee.github.io
```

Notes:
- Delete any existing A, AAAA or CNAME records on `@` and `www` that point at Google Sites first, or they will conflict.
- Keep MX and TXT records as they are; they are unrelated to Pages.
- Set TTL to 300–3600 while you cut over; raise it later if you want.
- Verify with `dig friendsoffur.org +short` — you should see the four GitHub IPs.

## Updating the site later

`index.html` is compiled output. Edit the source design, re-export, and replace the file — don't hand-edit the bundle.
