# ByteStreams

**Smarter Workflows, Stronger Results.**

The marketing site for ByteStreams, a healthcare data and AI consulting studio.
Static pages in pure HTML, Sass (7-1 architecture), and vanilla JS, with the blog
and case studies built by Eleventy.

## ✨ Overview

The site keeps the colours of the [ByteStreams Brand Kit v1.0](./ByteStreams-Brand-Kit.pdf)
on a light, warm "paper" design (December 2026 redesign). The homepage, top to bottom:

- **Hero** — "Get the authorization approved. Then make sure the money comes in." headline, CTAs,
  a sample assessment sheet, and a proof strip (25+ / 2.8 PB / 9 / 85%) with client names
- **Services** — Healthcare Consulting and AI & Data Services (both for healthcare), each a ruled
  list of offers, plus the three engagement steps
- **Built in Our Lab** — DialTone.med, AuthPulse and ScorePulse, then three consulting
  engagements, and the DialTone.med demo line
- **About** — Company intro, founder card, capability checklist
- **How we build** — six numbered engineering standards
- **Contact** — Toll-free and local numbers, email, office, and the form (with a topic field)
- **Header** — Logo with tagline (desktop only); nav is Services (dropdown) / Products /
  Case Studies / About / Blog; toll-free number 855-251-8277; "Book an Assessment" button.
  Contact appears only in the phone menu
- **Footer** — Row-based site map next to the brand block:
  - Company -> About -> Healthcare Consulting -> AI & Data Services -> Case Studies -> Customer Login
  - Product -> Products & Tools -> DialTone.med -> AuthPulse -> ScorePulse
  - Legal -> Privacy -> Terms -> SMS Terms -> Cookie Policy
  - Toll-free number and text links to LinkedIn, X and GitHub
- **Service and product pages** — `healthcare-consulting.html`, `ai-data-services.html`, `tools.html`
- **Legal pages** — `privacy.html`, `terms.html`, `cookies.html`, `sms-terms.html`
- **404** — Branded `404.html`, served for any missing path, so its links are absolute

The header and footer are repeated in every static page and in `src/_includes/header.njk` and
`footer.njk` for the blog and case studies. Change them in all of those places together.
`portal.html` and `admin.html` carry their own inline styles and are not part of the redesign.

## 🛠️ Tech Stack

- HTML5 (semantic, no framework)
- Sass (dart-sass) with the **7-1** architecture pattern
- Vanilla JavaScript (no bundlers)
- Eleventy for the blog and case studies (`src/` → `public/`)
- Newsreader (headlines), Inter (body), JetBrains Mono (labels and figures), from Google Fonts
- No icon font: arrows are text characters and status dots are drawn in CSS

## 🚀 Quick Start

```bash
npm install                 # one-time: installs dart-sass
npm run sass:watch          # watch-compile Sass to dist/css/main.css
# in another tab:
npm run serve               # python3 -m http.server 8000
```

Open `http://localhost:8000`.

### Test contact/email flow in local dev

The contact form posts to the Worker endpoint (`/api/contact`), so use Worker
dev mode for end-to-end email testing.

```bash
# one-time per machine: create .dev.vars with your key
# RESEND_API_KEY=...

npm run sass
npm run dev:worker
```

Then open `http://127.0.0.1:8787` and submit the contact form.

Quick API sanity check:

```bash
curl -i -X POST http://127.0.0.1:8787/api/contact \
  -H "Content-Type: application/json" \
  -d '{"name":"Dev Test","email":"you@example.com","message":"Hello from dev"}'
```

Expected success is `200` with `{"ok":true}`.

### Production build

```bash
npm run sass
```

Then deploy `index.html`, `dist/`, `js/`, and `assets/` to any static host.

## 📁 Structure

```text
bytestreams/
├── index.html
├── privacy.html
├── terms.html
├── cookies.html
├── sms-terms.html
├── 404.html
├── js/main.js
├── sass/
│   ├── abstracts/   # _variables.scss, _mixins.scss (brand tokens)
│   ├── base/        # _reset.scss, _typography.scss
│   ├── layout/      # _header.scss, _footer.scss
│   ├── components/  # _buttons.scss, _cards.scss, _contact-form.scss
│   ├── pages/       # _home.scss, _tools.scss, _blog.scss
│   └── main.scss    # entry point
├── dist/css/main.css   # generated — do not edit
├── assets/             # logos, favicon, brand marks
├── docs/               # policy and campaign copy/source docs
└── ByteStreams-Brand-Kit.pdf  # full brand kit v1.0
```

## 🎨 Design Tokens

Colors, type sizes, spacing, radii, depth and motion values live in
`sass/abstracts/_variables.scss`:

- Brand: **Stream Blue `#2563EB`**, Deep Stream `#1D4ED8` (links), Data Teal `#06B6D4`,
  green `#10B981`, amber `#F59E0B`; gradient blue → teal → green
- Surfaces: paper `#F5EFE3`, sheet `#FFFDF8` (raised cards), ink `#18222F` (text and rules).
  There are no dark sections
- Depth: `$lift` for raised sheets, `$well` for the recessed tray, pressable buttons
- Typography: Newsreader (headlines), Inter (body), JetBrains Mono (labels, figures, code)
- 4px spacing unit, radii 6 / 10 / 14 / 28 / 9999px

## ♿ Accessibility

- Logical heading structure, landmarks (`header`, `main`, `footer`, `nav`)
- `aria-expanded` / `aria-controls` on the mobile menu button
- Visible focus-ring using the brand blue
- Honors `prefers-reduced-motion` (Brand Kit §8)

## 📄 License

Copyright © 2026 ByteStreams. All rights reserved.
