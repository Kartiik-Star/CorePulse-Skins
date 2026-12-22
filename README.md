# CorePulse Skins — Builder & Moderated Community Gallery

Standalone static website for creating, previewing, downloading, and submitting **CorePulse v0.3** `.cpskin.json` overlay skins.

- **License:** MIT (`Copyright (c) 2026 Kartiik`) — see [`LICENSE`](./LICENSE)
- **Zero Build Required:** Pure HTML, CSS, and ES modules — deploy directly to **GitHub Pages** in under a minute!
- **Safe by Design:** Skins are declarative JSON only (colors, fonts, border, opacity, layout, and sensor IDs). Zero JavaScript or HTML executes inside a skin.

---

## Do You Need a Separate Repo?

**Recommended: Yes** (e.g., `Kartiik-Star/CorePulse-Skins`). Keeping it in its own repo gives you:
- Clean GitHub Pages URL (`https://kartiik-star.github.io/CorePulse-Skins/`)
- Separate GitHub Issues queue strictly for community skin submissions
- Zero clutter in the main CorePulse desktop app repo

---

## What's Included

- **`index.html`**, **`styles.css`**, **`app.js`** — Live draggable Skin Builder (all 36 sensors, 7 layouts, fonts, padding, corners, glow, blur, border style, 5 colors), **6 Starter Layout Templates**, **8 Ready-Made Skins**, `.cpskin.json` Import/Export, and **Submit for Approval**.
- **`skins.js`** — All 6 templates + 8 starter skins + 36 sensor definitions.
- **`config.js`** — Single settings file (`siteTitle`, `mainAppRepo`, `skinsRepo`, `submissionApiUrl`, `adminHashRoute`, `adminPasswordSha256`).
- **`worker.js`** — Optional **Cloudflare Worker** for **true server-side secret-link + password approval** (uses Cloudflare Secrets + KV — zero password ever touches browser source!).
- **`.github/workflows/deploy-pages.yml`** — Automatic GitHub Pages deployment on every push to `main`.
- **`LICENSE`** — Exact MIT License (`Copyright (c) 2026 Kartiik`).

---

## How Owner Approval Works (GitHub Issues — Zero Passwords!)

Anyone can **download their `.cpskin.json` immediately** and use it inside their own CorePulse app without approval. Only skins **posted to the public gallery** require your approval:

### Recommended — GitHub Issues Moderation (100% Free & Truly Secure)
No passwords to hide or leak — **only you (the GitHub repo owner)** can change labels or add skins to `skins.js`:
1. A creator opens **Submit Skin**, agrees to [`RULES.md`](./RULES.md) (no NSFW, no weird/suggestive anime, no racism/hate speech, no spam), and clicks **Submit via GitHub Issue**.
2. GitHub opens a pre-filled issue using [`.github/ISSUE_TEMPLATE/skin-submission.yml`](./.github/ISSUE_TEMPLATE/skin-submission.yml) labeled **`skin-submission`** + **`pending-review`**.
3. Create these 4 labels once in your GitHub repo (**Issues → Labels**):
   - `pending-review` (blue) — waiting for you to check
   - `on-hold` (yellow) — ask creator to tweak something before approving
   - `approved` (green) — copy the validated JSON into `skins.js`, push to `main`, close issue
   - `rejected` (red) — breaks rules or unusable, close issue with a short reason

### Optional Advanced — Cloudflare Worker (`worker.js`)
If you ever want a separate private web queue instead of GitHub Issues, deploy `worker.js` to Cloudflare Workers with KV `SKINS_KV` and server-side Secrets (`ADMIN_SECRET_PATH`, `ADMIN_PASSWORD`, `ALLOWED_ORIGIN`). Never put real passwords in `config.js`.

---

## Deploy to GitHub Pages

1. Create a new public repo named **`CorePulse-Skins`** on GitHub.
2. Upload all files inside this folder (including `.github/workflows/deploy-pages.yml`).
3. Go to **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. Done! Your site deploys automatically on every push to `main`.

---

## Privacy & About the Creator

- **I do not collect any data.** Zero analytics, zero tracking, zero ads, and zero accounts. See [`PRIVACY.md`](./PRIVACY.md).
- I am just a tech lover building free, open-source tools to make people's lives easier.
- If you enjoy CorePulse and CorePulse Skins, please **share this project and [star CorePulse on GitHub](https://github.com/Kartiik-Star/CorePulse)**! Stars and community growth help qualify CorePulse for **free SignPath Foundation code signing** and keep improving this project for everyone.
