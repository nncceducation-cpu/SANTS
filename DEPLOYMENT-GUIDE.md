# Deploying the SANTS website

This is a static site, so it can go live for free on **GitHub Pages**. You already created a
repository called **SANTS** — these steps put the site online, then (optionally) on a custom domain.

---

## Part 1 — Put the files in the SANTS repo (root)

Every file in this `sants-site/` folder must sit at the **root** of the repo (not inside a
subfolder), so that `index.html`, `styles.css`, `images/` and the favicons are all top-level.

### Option A — GitHub website (no command line)
1. Go to your **SANTS** repository on github.com.
2. Click **Add file → Upload files**.
3. Drag in **all** the contents of this folder — including the `images/` folder — then
   **Commit changes**.

### Option B — Git command line
From inside this folder:
```bash
git init
git add .
git commit -m "SANTS static website"
git branch -M main
git remote add origin https://github.com/<your-username>/SANTS.git
git push -u origin main
```

---

## Part 2 — Turn on GitHub Pages
1. In the SANTS repo: **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Branch: **main**, folder: **/ (root)**. Click **Save**.
4. Wait ~1–2 minutes. Your site appears at:
   `https://<your-username>.github.io/SANTS/`

> If images or styles look broken on the `github.io/SANTS/` URL, that's just the subpath — it all
> resolves correctly once you attach a custom domain (Part 4), which serves from the root.

---

## Part 3 — Buy a domain
Any registrar works (Namecheap, Cloudflare, GoDaddy, Google Domains successors, etc.).
Good, short options to check: **sants.ca**, **santsalberta.ca**, **sants-transport.ca**.
A `.ca` domain is usually ~CAD 12–20/year.

**After you pick the domain, update two files** so search engines use the right address
(find-and-replace `https://sants.ca` with your real domain):
- `robots.txt`
- `sitemap.xml`

---

## Part 4 — Connect the custom domain
1. In the repo, create a file named **`CNAME`** (no extension) at the root containing just your
   domain on one line, e.g.:
   ```
   sants.ca
   ```
   (Or set it in **Settings → Pages → Custom domain** and GitHub creates the CNAME file for you.)

2. At your **registrar's DNS** settings, add these records:

   **Apex domain (sants.ca):** four A records
   ```
   A   @   185.199.108.153
   A   @   185.199.109.153
   A   @   185.199.110.153
   A   @   185.199.111.153
   ```
   **www subdomain:** one CNAME
   ```
   CNAME   www   <your-username>.github.io
   ```
   Delete any default parking `CNAME www` or `@` URL-redirect the registrar added. Keep any
   existing email (`MX`, SPF `TXT`) records.

3. Back in **Settings → Pages**, wait until the domain shows a green check, then tick
   **Enforce HTTPS**. Propagation can take from a few minutes up to 24–48 hours.

---

## Part 5 — Get it found on Google
1. Add the site to **Google Search Console** (search.google.com/search-console).
   Use the **Domain** property (verify with a DNS TXT record) or the **URL-prefix** property
   (verify by uploading the `google….html` file it gives you to the repo root — very reliable on
   GitHub Pages).
2. In Search Console, submit the sitemap as the **full URL**: `https://sants.ca/sitemap.xml`.
3. Use **Request Indexing** for the home page and a couple of key pages. New sites take a few days
   to appear.
4. The biggest ranking lever is **backlinks**: link to the new site from the NNCC education
   platform, the sarnatnncc.ca site, AHS/NICU pages, and any team communications.

---

## Updating the site later
Edit the HTML/CSS, commit, and push (or re-upload) — GitHub Pages redeploys automatically within a
minute or two. If a change doesn't show, it's almost always browser cache: hard-refresh with
**Ctrl + F5** (favicons especially cache hard).

## Quick checklist
- [ ] All files (incl. `images/`) uploaded to the SANTS repo **root**
- [ ] GitHub Pages enabled (main / root)
- [ ] Site loads at `github.io/SANTS/`
- [ ] Domain purchased
- [ ] `robots.txt` + `sitemap.xml` updated with the real domain
- [ ] `CNAME` file + DNS records added
- [ ] Enforce HTTPS ticked
- [ ] Search Console verified + sitemap submitted
