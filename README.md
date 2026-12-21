# Badger Mountain Ski Hill — website mockup

A proposed new look for the Badger Mountain Ski Hill page
(current page: http://www.nwwintersportsman.com/BadgerMt/index2.htm).

This is a **design mockup**, not the official site. All text and photos come from the
current page on nwwintersportsman.com.

## What is here

| File | Purpose |
| --- | --- |
| `index.html` | The whole page (one page, no build step) |
| `styles.css` | All styles |
| `assets/` | Compressed photos and webcam snapshots copied from the current site |
| `README.md` | This file |

## How to preview

Open `index.html` in a browser. No server or build tools are needed.

## How to update the snow report

In `index.html`, find the `Snow status card` block (near the top of `<main>`).
Change the date line and the two numbers:

```html
<p class="status-time">Latest update: Sunday, Dec 20, 2026 · 4:32 pm</p>
<span class="big-num">4<span class="unit">in</span></span>   <!-- new snow today -->
<span class="big-num">1<span class="unit">in</span></span>   <!-- base snow -->
```

## Notes before going live

- **Webcams:** the mockup uses snapshots taken Dec 20, 2026. The current camera images
  are served over plain HTTP, which GitHub Pages (HTTPS) will not load. Camera images
  need to be served over HTTPS and refreshed every 5 minutes.
- **Weather station:** same as webcams. The snapshot is a static image.
- **Mockup bar:** remove the `.mockup-bar` block in `index.html` and the
  `.footer-fine` line when the site becomes official.
- **Hours, prices and rules:** copy taken from the current page on Dec 21, 2026.
  Please confirm before publishing.

## Publishing (GitHub Pages)

The site is served from the `master` branch root at:
https://ajmcallister27.github.io/badger-mountain-ski-hill/
