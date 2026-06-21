# Discourse Integration — Setup Guide

Your Discourse forum lives at **https://community.myyoganetwork.org** and your site at **https://www.myyoganetwork.org**. The landing page now uses Discourse two ways. Both need a one-time admin setting in Discourse.

---

## 1. "Latest from the community" live feed (already on the page)

The landing page fetches `https://community.myyoganetwork.org/latest.json` in the browser and renders the 6 most recent topics. For a browser on `www.myyoganetwork.org` to read JSON from `community.myyoganetwork.org`, Discourse must allow cross-origin (CORS) requests from your site.

**Enable CORS in Discourse** (one of two ways):

**A) App config (recommended, survives rebuilds)** — edit `/var/discourse/containers/app.yml` on your DigitalOcean droplet:
```yaml
env:
  DISCOURSE_ENABLE_CORS: true
  DISCOURSE_CORS_ORIGIN: 'https://www.myyoganetwork.org,https://myyoganetwork.org'
```
then rebuild:
```
cd /var/discourse
./launcher rebuild app
```

**B) Admin UI** — Admin → Settings → search **"cors origins"**, add:
```
https://www.myyoganetwork.org
https://myyoganetwork.org
```
(The `DISCOURSE_ENABLE_CORS` env must be true for this to take effect.)

If CORS isn't enabled, the section gracefully falls back to an "Open the community →" button — nothing breaks.

---

## 2. Discourse comments on the page (blog-style embed — already on the page)

The page includes Discourse's official embed (`embed.js`) in a `#discourse-comments` div. Discourse will auto-create a forum topic for the page URL and show the comment thread inline. You must whitelist the site as an embeddable host.

**Set up embedding in Discourse:** Admin → Customize → **Embedding**
1. **Allowed Hosts** → add: `www.myyoganetwork.org` (and `myyoganetwork.org`)
2. Set a **default category** for the auto-created comment topics (e.g. create a "Website Comments" category).
3. Set a **default embed username** (the account that owns the auto-created topics, e.g. `system` or your admin user).
4. Save.

The snippet already on the page (no change needed):
```html
<div id="discourse-comments"></div>
<script type="text/javascript">
  window.DiscourseEmbed = {
    discourseUrl: 'https://community.myyoganetwork.org/',
    discourseEmbedUrl: 'https://www.myyoganetwork.org/'
  };
  (function() {
    var d = document.createElement('script'); d.async = true;
    d.src = window.DiscourseEmbed.discourseUrl + 'javascripts/embed.js';
    document.head.appendChild(d);
  })();
</script>
```

### Reusing the comments embed on future blog posts
On each blog post page, use the **same snippet** but set `discourseEmbedUrl` to that post's unique URL:
```js
window.DiscourseEmbed = {
  discourseUrl: 'https://community.myyoganetwork.org/',
  discourseEmbedUrl: 'https://www.myyoganetwork.org/blog/my-post-slug/'
};
```
Discourse keys the comment topic to `discourseEmbedUrl`, so each post gets its own thread.

---

## Notes
- The feed (CORS) and the comments (Embedding hosts) are **separate** Discourse settings — enable both.
- Nothing here exposes admin keys; it's all public-read embedding.
- After enabling, hard-refresh the page (Ctrl/Cmd+Shift+R).
