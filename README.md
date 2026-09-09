# Chatilus Site

Official website source for [Chatilus](https://chatilus.app) — a local-first browser for AI conversation history.

Static landing page built with [Astro](https://astro.build). Deployed via Cloudflare Pages.

## Local Development

```bash
npm install
npm run dev
```

Open [http://localhost:4321](http://localhost:4321) in your browser.

## Build

```bash
npm run build
npm run preview
```

Production output is written to `dist/`.

## GitHub

Source is hosted at:

```text
git@github.com:manxisuo/chatilus-site.git
```

## Cloudflare Pages Deployment

1. In Cloudflare Dashboard → **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**.
2. Select the `manxisuo/chatilus-site` repository.
3. Configure build settings:

| Setting | Value |
|---------|-------|
| Production branch | `main` |
| Framework preset | Astro |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Root directory | `/` |

4. Save and deploy. Each push to `main` triggers a new build.

## Custom Domain

- **Primary domain:** `chatilus.app`
- **Optional:** `www.chatilus.app`

In Cloudflare Pages → your project → **Custom domains**, add `chatilus.app`.

For `www.chatilus.app`, add it as a secondary domain and configure a redirect to `chatilus.app` (Cloudflare **Redirect Rules** or **Bulk Redirects**).

DNS (if the domain is on Cloudflare):

- `chatilus.app` → CNAME to your `*.pages.dev` hostname (proxied)
- `www` → CNAME to the same hostname, then redirect to apex

## Notes

- This site is static.
- No backend is required.
- Product links point to [manxisuo/chatilus](https://github.com/manxisuo/chatilus).
- No conversation data is collected by this site; language preference may use localStorage.
