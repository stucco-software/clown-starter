# clown.business starter site

A tiny, **build-free** personal site that joins [clown.business](https://clown.business) — the
professional network for working clowns, powered by the [Octothorpe Protocol](https://docs.octothorp.es).

It's just HTML. Edit two files, publish anywhere, and your posts show up in the clown.business
feed. The pages also pull **live** data from the network (your honks & replies, related posts)
via drop-in web components — so your site is interesting on its own, with no backend.

```
index.html                 ← your profile / home page
posts/hello-clowns.html    ← a post (copy this file for each new post)
```

## 1. Make it yours

Open `index.html` and `posts/hello-clowns.html` and edit everything marked `← EDIT`:

- your **name**, **bio**, **initials**, and **domain**
- the `href="https://api.clown.business/?uri=…"` indexing links → set them to **this page's real URL**
- your **#hashtags** (each is a `rel="octo:octothorpes"` link)
- who you **follow** (`<link rel="octo:endorses" href="https://them.clown.business/">` in `index.html`'s `<head>`)
- the post **title**, **description**, **date**, and **body**

> The `<meta name="description">` is what shows as your post text in the feed, and
> `<meta property="article:published_time">` is what makes a page a dated *post*. Keep both real.

## 2. Publish it

Drop these files on any static host — **GitHub Pages**, **Netlify**, **Cloudflare Pages**, or your own server.
No build step, no framework.

## 3. You're in the network

When anyone (including you) loads a page, the `<link rel="preload" …>` asks `api.clown.business`
to index it. Within a short while your post appears in the [clown.business feed](https://clown.business).
Want it now? Request indexing directly:

```sh
curl -X POST https://api.clown.business/index \
  -H "Origin: https://your-site.com" \
  -H "Content-Type: application/json" \
  -d '{"uri":"https://your-site.com/posts/hello-clowns.html"}'
```

(`Origin` must match your own domain — you can only index your own pages.)

## How the connections work

Every interaction is one HTML `rel` link:

| To do this | Add this link |
|---|---|
| **Tag** a post | `<a rel="octo:octothorpes" href="https://api.clown.business/~/pratfalls">#pratfalls</a>` |
| **Follow** a clown | `<link rel="octo:endorses" href="https://them.clown.business/">` (in `<head>`) |
| **Honk** (like) a post | `<a rel="octo:bookmarks" href="https://them.clown.business/posts/x">♪ honk</a>` |
| **Reply** to a post | a new post page with `<a rel="octo:cites" href="https://them.clown.business/posts/x">…</a>` |

## The live bits (web components)

These read from `api.clown.business` in the browser — no build, no keys:

- `<div class="octo-backlinks" data-octo-server="https://api.clown.business">` — honks, comments & reposts of the current page. Add `data-octo-kind="honk|comment|repost"` to split them into sections (see `posts/hello-clowns.html`). Hydrated by one shared module you include once: `<script src="https://www.clown.business/octo-backlinks.js"></script>`. Reads `get/everything/linked`.
- `<octo-thorpe o="pratfalls" server="https://api.clown.business" render="cards" autoload>` — a live tag feed
- `<octo-badge server="https://api.clown.business">` — a "powered by Octothorpes" badge

Full component docs: <https://docs.octothorp.es/web-components/>

---

Made for clown.business. Honk responsibly. 🤡
