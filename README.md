# ludlab.co

Placeholder site. Plain static HTML/CSS, no build step.

## Preview locally

```sh
python3 -m http.server 8000
```

Open http://localhost:8000.

## Deploy (GitHub Pages)

1. Push to a GitHub repo.
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. `CNAME` already contains `ludlab.co`. At your DNS provider, point the apex domain at GitHub Pages:
   - `A` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Optional `www` → `CNAME` to `<org>.github.io`
4. Once DNS resolves, tick "Enforce HTTPS" in Pages settings.
