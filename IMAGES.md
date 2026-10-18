# Images — find any slot in five seconds

Every image position in `index.html` is tagged with a numbered marker. Open the file, press **Ctrl+F** (Cmd+F on Mac), type the marker, hit Enter. The image link is on the line directly below it.

Search for `===== IMG` to jump between all of them.

---

## The marker index

| Marker | Currently points to | Page and section |
|---|---|---|
| **IMG 1** | `images/sensor-module.jpg` | Home — "Three things happen every ride" |
| **IMG 2** | `images/race-view.jpg` | Home — "The three things that make it different" |
| **IMG 3** | `images/sensor-module.jpg` | Product — **Hardware** tab |
| **IMG 4** | `images/rider-headset.jpg` | Product — **Application** tab |
| **IMG 5** | `images/companion-app.jpg` | Product — **Data** tab |
| **IMG 6** | `images/race-view.jpg` | For business — "Races are inventory" |
| **IMG 7** | `images/founder-lakshit.jpg` | Company — founder photo |
| **IMG 8** | `images/founder-anoop.jpg` | Company — founder photo |
| **IMG 9** | `images/rider-headset.jpg` | Homepage gallery, slide 1 |
| **IMG 10** | `images/race-view.jpg` | Homepage gallery, slide 2 |
| **IMG 11** | `images/sensor-module.jpg` | Homepage gallery, slide 3 |
| **IMG 12** | `images/companion-app.jpg` | Homepage gallery, slide 4 |
| **IMG 13** | logo (built into the file) | Header — leave alone |
| **IMG 14** | logo (built into the file) | Footer — leave alone |

Line numbers are deliberately not listed here. They shift the moment you edit anything, and then the guide lies to you. The markers travel with the code, so they never go stale.

---

## Three ways to change an image

### 1. Swap a picture, keep everything else — no code editing at all

Put your new file in the `images/` folder using **the same filename**, replacing the old one. Every marker pointing at that filename updates at once. Overwriting `sensor-module.jpg` handles IMG 1, IMG 3 and IMG 11 in one move.

This is the right method about 90% of the time.

### 2. Point one slot at a different file

Find the marker. On the line below it, change the filename:

```html
<!-- ===== IMG 1 ===== HOME — "Three things happen every ride" -->
<img src="images/YOUR-NEW-FILE.jpg" alt="Describe what is in the picture" loading="lazy" width="1000" height="545">
```

Change three things, not one:

- `src` — the file
- `alt` — what's in the picture, in plain words. Screen readers read this aloud and Google indexes it.
- `width` / `height` — the image's real pixel dimensions, or the page will jump around as it loads.

**IMG 9–12** look slightly different because they sit in the script section:

```js
// ===== IMG 9 ===== GALLERY slide 1
{ id:'rider',  src:'images/rider-headset.jpg', t:'Riding in mixed reality',
  d:'The caption shown under the image and in the pop-up viewer.' },
```

Edit `src`, `t` (title) and `d` (caption). Leave `id` alone unless you know what links to it.

### 3. Add a brand-new image

**To the gallery:** drop the file into `images/`, then add one entry beside IMG 9–12:

```js
{ id:'prototype', src:'images/prototype-v1.jpg', t:'First working prototype',
  d:'The NodeMCU wired to a test cycle in the workshop.' }
```

The grid and the pop-up viewer pick it up automatically.

**Anywhere else on a page:** paste this block where you want it to appear.

```html
<figure>
  <button class="shot" data-img="sensor" style="aspect-ratio:16/9" aria-label="Enlarge this image">
    <!-- ===== IMG 15 ===== describe where this is -->
    <img src="images/your-file.jpg" alt="Describe what is in the picture" loading="lazy" width="1000" height="545">
    <span class="zoom"><svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5M11 8v6M8 11h6"/></svg></span>
  </button>
  <figcaption>Your caption.</figcaption>
</figure>
```

`data-img` must match an `id` from the gallery list — that's what tells the pop-up viewer which image to open when someone clicks.

---

## Preparing an image before you add it

- **Width:** 1000–1400px. Larger only slows the site down; nobody sees the difference.
- **Format:** JPG for photos. PNG only when you need a transparent background.
- **File size:** under 150KB each. [squoosh.app](https://squoosh.app) does it free in your browser.
- Never drop in a 4MB camera file. On mobile data — most of your visitors — the page will crawl.

## Check these two things every single time

**Scan for brand names.** Three of the four current renders had a competitor's name printed on the bike frame and crank arm; I removed it. Image generators do this constantly. Zoom into frames, screens and packaging before anything goes live.

**Renders must stay labelled as renders.** If it isn't a photograph of a real device, the "Concept render" badge and the red banner on the homepage stay put. The day you swap in real prototype photos, delete that banner — search for `Read this first` — and drop the badge using `class="shot noflag"` plus `.noflag::after{display:none}` in the stylesheet. That will be a good day.
