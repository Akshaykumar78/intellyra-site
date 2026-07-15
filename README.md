# Intellyra — product website

Static site for **Intellyra**, a SaaS study copilot: chat with your own books,
answers cited to the page. No build step, no dependencies.

```
index.html      landing page (chat demo hero, features, how-it-works schematic,
                pricing, early-access form)
about.html      founder story, the Lyra-constellation story, product beliefs
help.html       Help & FAQ — native <details> accordions, no JS
contact.html    contact form (backend-free: composes a mailto in the visitor's mail app)
privacy.html    privacy policy   (DPDP Act 2023 + GDPR aware, dated 15 July 2026)
terms.html      terms & conditions (India governing law, AI-specific clauses)
style.css       all styling — design tokens at the top of the file
favicon.svg     Lyra-constellation mark (browser tab)
logo.svg        512px master logo (PNG exports: logo-1024.png, logo-linkedin-300.png)
banner-linkedin.svg  1128×191 banner master (export: banner-linkedin.png)
```

Every page shares the same header nav (Features · How it works · Pricing · Help ·
Get early access) and footer (About · Help · Contact · Privacy · Terms · LinkedIn).

## Preview locally

Just open `index.html` in a browser, or:

```bash
cd intellyra-site && python3 -m http.server 8080
# → http://localhost:8080
```

## Deploy (pick one, all free tier)

- **Netlify** — drag the `intellyra-site` folder onto https://app.netlify.com/drop. Done.
- **Vercel** — `npx vercel` inside the folder.
- **GitHub Pages** — push to a repo, enable Pages on the main branch.
- **Cloudflare Pages** — connect the repo or direct-upload the folder.

## Domain & hosting (live setup)

**Domain:** `intellyra.tech`, registered at get.tech on 15 July 2026.
**Hosting:** GitHub Pages from the `Akshaykumar78/intellyra-site` repo (main branch, root).

DNS records at get.tech pointing the domain at GitHub Pages:

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | akshaykumar78.github.io |

To publish changes: edit files, then `git add -A && git commit -m "..." && git push`
from this folder — GitHub Pages redeploys automatically in ~1 minute.

(Historical note: `intellyra.com` / `.in` / `.ai` were all whois-available on
2026-07-15 if the brand ever wants them; re-verify before buying.)

## Customising

- **Company details** — the placeholder email `hello@intellyra.com` appears in all
  three HTML files; search-and-replace once you have real mail set up.
- **Colours/typography** — every token is in `:root` at the top of `style.css`.
  Palette is colourblind-safe (blue/amber, no red-vs-green) and high-contrast
  (~13:1 ink-on-paper), with no pure black.
- **Legal pages** — solid standard startup terms, but have a lawyer review them
  before relying on them in real contracts, especially §10 (liability cap) and the
  GST/payment terms.

## LinkedIn

See `linkedin-page.md` for the ready-to-paste page content and setup steps.
