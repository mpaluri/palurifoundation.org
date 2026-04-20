# palurifoundation.org

Site for the Paluri Foundation. Plain static HTML, deployed via GitHub Pages.

## Deploy

1. Push this repo to `github.com/mpaluri/palurifoundation.org`.
2. GitHub → Settings → Pages → Source: `Deploy from a branch`, Branch: `main`, Folder: `/ (root)`.
3. The `CNAME` file already specifies `palurifoundation.org`. GitHub Pages picks it up automatically.

## DNS (at your registrar)

Apex (`palurifoundation.org`) — four A records:

```
A  @  185.199.108.153
A  @  185.199.109.153
A  @  185.199.110.153
A  @  185.199.111.153
```

Optional IPv6:

```
AAAA  @  2606:50c0:8000::153
AAAA  @  2606:50c0:8001::153
AAAA  @  2606:50c0:8002::153
AAAA  @  2606:50c0:8003::153
```

`www` subdomain — CNAME:

```
CNAME  www  mpaluri.github.io
```

## HTTPS

After DNS propagates, Settings → Pages → check **Enforce HTTPS**.

## Files

- `index.html` — the Foundation site
- `CNAME` — tells GitHub Pages which custom domain to serve
