# samuelegiambra.com

Single-page static site. No build step, no dependencies. Edit `index.html`, push, done.

## Files

- `index.html`: the entire site (markup and styles in one file)
- `CNAME`: tells GitHub Pages which custom domain to serve (keep this file in the repo root)
- `cv.pdf`: add your CV here (the footer links to it)

## 1. Publish on GitHub Pages

```bash
cd site
git init
git add .
git commit -m "Initial site"
# create an empty public repo on github.com named "website" (or anything), then:
git remote add origin git@github.com:YOUR_USERNAME/website.git
git branch -M main
git push -u origin main
```

On github.com: repo, Settings, Pages. Under "Build and deployment", set Source to
"Deploy from a branch", branch `main`, folder `/ (root)`. Save.

Within a minute the site is live at `https://YOUR_USERNAME.github.io/website/`.
Check it looks right before touching DNS.

Then, still in Settings, Pages: under "Custom domain", enter
`www.samuelegiambra.com` and save. It will show a DNS check error until step 2
is done. That is expected.

## 2. Squarespace DNS changes

You are in the right place already: Domains, samuelegiambra.com. Go to the
**DNS** tab in the left sidebar.

**Delete the old Google Sites records.** You will likely see a CNAME for `www`
pointing to `ghs.googlehosted.com` (or similar Google host), and possibly A
records or a forwarding rule created by Google Sites. Delete those. Do not
touch MX or any email-related records if you have them.

**Remove domain forwarding.** The Overview page shows "Forwards to
http://www.samuelegiambra.com". Find that forwarding rule (usually under the
Website or Forwarding section of the domain, or at the top of the DNS page)
and delete it. GitHub will handle the apex-to-www redirect instead.

**Add these records** in the DNS tab, Custom records:

| Host | Type  | Data |
|------|-------|------|
| @    | A     | 185.199.108.153 |
| @    | A     | 185.199.109.153 |
| @    | A     | 185.199.110.153 |
| @    | A     | 185.199.111.153 |
| www  | CNAME | YOUR_USERNAME.github.io |

Note: the CNAME target is `YOUR_USERNAME.github.io`, with no repo name and no
trailing slash, regardless of what the repo is called.

## 3. Finish on GitHub

Back in repo Settings, Pages: the custom domain check should pass once DNS
propagates (minutes to a few hours). When the certificate is provisioned,
check **Enforce HTTPS**.

## 4. Retire the old site

In Google Sites: open the old site, Settings (gear), Custom domains, remove
the mapping, then Publish menu, Unpublish.

## Verify

- `https://www.samuelegiambra.com` loads the new site over HTTPS
- `https://samuelegiambra.com` (no www) redirects to www
- `dig +short www.samuelegiambra.com` returns YOUR_USERNAME.github.io then the GitHub IPs

## Updating the site later

```bash
# edit index.html, then
git add -A && git commit -m "Update" && git push
```

Live in under a minute.
