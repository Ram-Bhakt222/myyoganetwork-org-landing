# myyoganetwork.org — Deploy & DNS Notes

## What's done (GitHub Pages)
- **Repo:** https://github.com/Ram-Bhakt222/myyoganetwork-org (public)
- **Files on `main`:** `index.html`, `CNAME` (contains `myyoganetwork.org`)
- **Pages:** enabled — Source = Deploy from a branch, Branch = `main` / `(root)`
- **Custom domain:** `myyoganetwork.org` (set automatically from the CNAME file)
- Status: site builds from `main`; "DNS check unsuccessful" until the DNS step below is done.
- Note: the confidential **Satyavathi research PDF, onboarding sequence, and interview doc were intentionally NOT pushed** to the public repo — they stay local only.

## Current state of the domain
`myyoganetwork.org` currently **redirects to myyoganetwork.com** at HostGator. Repointing the `.org` DNS to GitHub replaces that redirect with the new landing page. Email (MX records) is unaffected by this change.

## ✅ STATUS (applied 2026-06-15)
- Repo, files, Pages, and custom domain: **done**.
- **HostGator DNS: DONE** — apex `@` repointed from `108.179.232.143` to the four GitHub A records (`185.199.108–111.153`). Email (MX), SPF (TXT), `community` (Discourse), `n8n`, and all other records were left untouched.
- GitHub Pages is now showing **"DNS Check in Progress"** — it verifies automatically once DNS propagates (minutes up to a few hours on the 4-hour TTL).
- **Remaining (auto/your click):** once GitHub's DNS check goes green, tick **Enforce HTTPS** in Settings → Pages. `www` still CNAMEs to the apex, so it resolves to GitHub too.

---

## DNS step (reference) — HostGator Advanced DNS Manager for myyoganetwork.org

**1. Remove** the existing apex redirect/forwarding and any existing `A` record for `@` (host `myyoganetwork.org`).

**2. Add four A records** for the apex (`@` / `myyoganetwork.org`), all pointing to GitHub Pages:
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

**3. (Optional) Add four AAAA records** for IPv6:
```
2606:50c0:8000::153
2606:50c0:8001::153
2606:50c0:8002::153
2606:50c0:8003::153
```

**4. Add a CNAME** for `www`:
```
www  →  ram-bhakt222.github.io
```

**5. Back in GitHub** (Settings → Pages) click **Check again**, then once DNS verifies, tick **Enforce HTTPS**. DNS can take from a few minutes up to a few hours to propagate.

## Rollback
If you want the old behavior back, restore the apex redirect/forwarding to myyoganetwork.com in the HostGator Zone Editor and remove the four GitHub A records.

## Future edits to the live page
Edit `index.html` in the repo (web editor or `git push`); GitHub Pages redeploys automatically within a minute.
