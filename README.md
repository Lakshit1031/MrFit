# MR-Fit website

A single-file static site. No build step, no dependencies, no server. Open `index.html` and it works.

| File | What it is |
|---|---|
| `index.html` | The whole site — seven pages, styles and scripts |
| `images/` | All six photos. Swap a file here and every page using it updates |
| `IMAGES.md` | The IMG 1–14 marker index: how to find and change any image |
| `netlify.toml` | Publish directory + security headers |
| `robots.txt` / `sitemap.xml` | Update the URLs to your real domain |

## Deploy — pick one

**Netlify:** app.netlify.com/drop, drag this folder on. Live instantly.
**Vercel:** `npm i -g vercel`, run `vercel` in this folder.
**GitHub Pages:** push to a repo → Settings → Pages → `main`, `/ (root)`.
**Cloudflare Pages:** connect the repo, empty build command, output `/`.

Hash routing (`#/pricing`) means no host needs rewrite rules.

---

## Read this before you publish: the images

### I removed a competitor's trademark from three of them

Three of the four renders had **"S-PELOTON X"** printed on the bike frame and crank arm — on the crank in the sensor close-up it was large and fully legible. Peloton is a live trademark and your nearest competitor. I inpainted the text out of all three and verified each at high magnification. The companion-app render was already clean.

If you generate more renders, check every frame for this before it goes anywhere. Image models pull real brand names in constantly, and a concept image of your product wearing a competitor's name is both a legal exposure and an own goal in front of investors.

### They are labelled as AI renders, deliberately

These images look like product photography for a product that does not exist. Publishing them unlabelled would have undone the whole content clean-up. So:

- A red banner sits above the gallery stating they're AI-generated concept renders and no prototype has been photographed.
- Every image carries a "Concept render" badge and a caption.
- **I left the "AI-generated content" watermarks in place.** That's a provenance marker — removing it is a different act from removing someone else's trademark, and I wasn't going to do it without asking. Say the word if you want them cropped, but I'd keep them.

### The renders show metrics your hardware can't measure

Two images display **heart rate (154 BPM)** and **pedal power zones**. Your build is an IR sensor reading RPM — it measures neither. Anyone technical who reads your Technology page and then looks at the renders will spot the mismatch in seconds.

Rather than hide it, the captions name it: "beyond what the current sensing kit measures." Reading as a team that knows the limits of its own build is worth more than the extra feature would have been.

**Replace all four with real photos the moment there's a prototype to shoot.** A blurry phone photo of a working device beats the best render you can generate.

---

## What's interactive

| Element | Where |
|---|---|
| Cadence slider driving speed, calories, distance and race position | Home hero |
| Concept gallery with lightbox — click, arrow keys, Esc, focus restored | Home |
| Clickable component markers on the bike diagram | Home |
| Six-stage signal path with detail panel | Technology |
| Hardware / Application / Data tabs with arrow-key navigation | Product |
| FAQ accordion | Pricing |
| Copy-email button, back-to-top, scroll reveals, mobile drawer | Everywhere |

All keyboard-operable, all respecting `prefers-reduced-motion`, images lazy-loaded with real alt text.

**Page weight is 164KB** for `index.html`, plus about 260KB of images that load lazily as you scroll. Images live in `images/` as normal files, so you can swap one by overwriting it — no code editing needed.

Every image slot in `index.html` is tagged `<!-- ===== IMG 1 ===== -->` through `IMG 14`. Ctrl+F the marker and the link is on the next line. Full index in `IMAGES.md`.

---

## Before you go live

1. **Wire the contact form.** Free form at [formspree.io](https://formspree.io), replace `YOUR_FORM_ID` in `index.html`. Until then the form tells people to email instead.
2. **Real email.** `hello@mrfit.in` is a placeholder — four occurrences.
3. **Confirm the address.** Ghaziabad is inferred from ABES Engineering College.
4. **Domain** in `robots.txt` and `sitemap.xml`, plus an `og:image` (1200×630) so shared links look right.
5. **Verify the ICMR-INDIAB figures** (254M / 351M). They're cited in your deck but I could not independently confirm them, and they're the most quotable numbers on the site.

## Content provenance

Everything factual traces to your deck: the problem framing and obesity figures, the IoT + MR solution, the hardware and application component lists, the four technology pillars, the three product features, the B2C and B2B model, all pricing, the competitor table, the three-month plan, the four scalability phases, and both founders' names, photos and skills.

Earlier drafts contained invented specs, response-time promises and a fabricated retention statistic. All removed. Tense is future throughout, with pre-launch badges on Home, Product and Pricing, and an FAQ that answers "Can I buy one today?" with "No."

## Editing

Each page is a `<section class="view" data-route="/something">` inside `<main>`. Copy one, give it a new route, add a matching `<a href="#/newroute">` to `<nav class="main">`.

Colours live at the top of the `<style>` block: `--violet-hi` `#A397E9` and `--violet-deep` `#5745D5` from your logo, `--ink` `#050F18`, `--red` `#E11D2A`, `--cyan` `#22C1DC`.
