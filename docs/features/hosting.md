# Hosting (GitHub Pages)

**What it does:** Publishes the repo as a static site.

**Where it lives:** GitHub repo `zakowxd/wt-tab`, Pages source = branch `main`,
folder `/` (root). `.nojekyll` disables Jekyll processing.

**URL:** https://kasujekurwy.pl/ (`zakowxd.github.io/wt-tab/` redirects there).

**Custom domain:** `kasujekurwy.pl`, stored in the `CNAME` file at repo root.
1. DNS at home.pl:
   - `A @` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME www` → `zakowxd.github.io.` (home.pl requires the trailing dot)
2. Repo Settings → Pages → Custom domain holds the domain. Tick
   "Enforce HTTPS" once GitHub has issued the certificate.

**Gotchas:**
- Do not delete the `CNAME` file: without it Pages drops the custom domain.
- Pages on a free account requires a public repo; every file here is public.
