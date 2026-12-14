# christopheracree.com

A minimal Hugo site: your name, social links, a list of essays, and an About page. GitHub Pages hosts it for free.

## Write an essay

1. Make a new file in `content/essays/`, like `my-essay.md`.
2. Put this at the top, then write in Markdown below it:

   ```
   ---
   title: "My essay"
   date: 2026-12-20
   ---
   ```
3. Commit and push to `main`. The site rebuilds itself in about a minute.

Add `draft: true` to the top of a file to keep it off the live site.

## Edit the basics

- Name, tagline and social links: `hugo.toml`.
- Bio: `content/about.md`.
- Look: `assets/css/site.css`.

Preview locally with `hugo server -D` (install Hugo with `brew install hugo`).

## One-time setup (GitHub Pages)

### 1. Create the repository
1. Go to https://github.com/new while signed in as `caacree`.
2. Repository name: `christopheracree.com`. Visibility: **Public**. Leave "Add a README", .gitignore and license unticked.
3. Click **Create repository**.

### 2. Push the site
In Terminal:

```
cd ~/Documents/personal_website/site
rm -f .github/workflows/.probe; mkdir -p .github/workflows && mv deploy.yml .github/workflows/   # first time only
git init -b main
git add .
git commit -m "First version of the site"
git remote add origin https://github.com/caacree/christopheracree.com.git
git push -u origin main
```

### 3. Turn on Pages
1. In the repository, open **Settings → Pages**.
2. Under "Build and deployment", set **Source** to **GitHub Actions**.
3. Open the **Actions** tab. If the first "Deploy site to GitHub Pages" run failed because Pages was off, click it and choose **Re-run all jobs**. Wait for a green check (about a minute).

The `caacree.github.io/christopheracree.com/` address will look unstyled. That's expected: the site is built for your own domain.

### 4. Verify the domain (protects it from being claimed by someone else)
1. Click your profile photo → **Settings → Pages** (your account settings, not the repository's).
2. Click **Add a domain**, enter `christopheracree.com`, and GitHub shows a TXT record.
3. Add that TXT record at Namecheap (step 6), then come back and click **Verify**.

### 5. Set the custom domain
1. Back in the repository, **Settings → Pages → Custom domain**: enter `christopheracree.com` and click **Save**.
2. The DNS check will fail until step 6 is done. That's fine.

### 6. DNS at Namecheap
1. Namecheap → **Domain List** → **Manage** next to christopheracree.com → **Advanced DNS**.
2. Delete the parking records Namecheap adds by default (usually a `CNAME` for `www` pointing at parkingpage.namecheap.com and a `URL Redirect` for `@`).
3. Add these records (TTL: Automatic):

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | caacree.github.io. |
| TXT | (from step 4) | (from step 4) |

4. Wait 10 to 60 minutes. In **Settings → Pages** the check should say "DNS check successful".
5. Tick **Enforce HTTPS**. If it's greyed out, GitHub is still issuing the certificate; try again in an hour.

Then visit https://christopheracree.com.

## Moving the domain to AWS later

- Moving DNS to Route 53 costs about $0.50 a month for the hosted zone. A registrar transfer to Route 53 charges one year of renewal, which extends your registration.
- First, in Route 53 → **Hosted zones**, create a zone for christopheracree.com and add the same A, CNAME and TXT records as above (A record: one record with all four IPs on separate lines).
- At Namecheap, turn off the domain lock and get the authorization code. Then in Route 53 → **Registered domains → Transfer in**, start the transfer and choose the hosted zone you made, so the site keeps working.
