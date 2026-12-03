# Hosting (GitHub Pages)

**What it does:** Publishes the repo as a static site.

**Where it lives:** GitHub repo `zakowxd/wt-tab`, Pages source = branch `main`,
folder `/` (root). `.nojekyll` disables Jekyll processing.

**URL:** https://zakowxd.github.io/wt-tab/

**Custom domain (not set yet):**
1. DNS at the registrar:
   - `A @` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME www` → `zakowxd.github.io`
2. Repo Settings → Pages → Custom domain → enter the domain (this commits a
   `CNAME` file), then tick "Enforce HTTPS" once the certificate is issued.

**Gotchas:**
- Set the custom domain only after DNS points to GitHub; otherwise the
  `github.io` URL redirects to a domain that does not resolve yet.
- Pages on a free account requires a public repo; every file here is public.
