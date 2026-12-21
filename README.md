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
| `README.md` | This file |

Live preview: https://ajmcallister27.github.io/badger-mountain-ski-hill/

## How to update the snow report

In `index.html`, find the `Snow status card` block (near the top of `<main>`).
Change the date line and the two numbers:

```html
<p class="status-time">Latest update: Sunday, Dec 20, 2026 · 4:32 pm</p>
<span class="big-num">4<span class="unit">in</span></span>   <!-- new snow today -->
<span class="big-num">1<span class="unit">in</span></span>   <!-- base snow -->
```

## How the photos and cameras work

The current photos and camera images are on a plain HTTP server. GitHub Pages only
serves HTTPS, and browsers block HTTP images on an HTTPS page. So the mockup loads
each image through **images.weserv.nl**, a free image proxy that converts the image
to WebP and serves it over HTTPS:

```
https://images.weserv.nl/?url=www.nwwintersportsman.com/snowstake/000.jpg&w=640&output=webp&q=60
```

Because the images load live on each visit, the webcams and the weather station in
the mockup show current pictures.

## Notes before going live

- **Cameras:** for the real site, host the camera images over HTTPS (for example in
  this GitHub repo or on a server with a certificate). Do not depend on the free
  proxy forever.
- **Mockup bar:** remove the `.mockup-bar` block in `index.html` and the
  `.footer-fine` line when the site becomes official.
- **Hours, prices and rules:** copy taken from the current page on Dec 21, 2026.
  Please confirm before publishing.

## Publishing (GitHub Pages)

The site is served from the `master` branch root at:
https://ajmcallister27.github.io/badger-mountain-ski-hill/
