# Badger Mountain Ski Hill — website mockup

A proposed new look for the Badger Mountain Ski Hill page
(current page: http://www.nwwintersportsman.com/BadgerMt/index2.htm).

This is a **design mockup**, not the official site. Text and photos come from the
current page on nwwintersportsman.com, the hill's trail map, and emails from Steve
Hickman (hill manager).

## What is here

| File | Purpose |
| --- | --- |
| `index.html` | The whole page (one page, no build step) |
| `styles.css` | All styles |
| `trail-map.jpg` | Trail map, 2200 px wide copy of the photo Steve sent |
| `brand-mark.png` | The hill's crest logo (shield and banner), cut from the trail map. Used in the page header |
| `brand-logo.png` | Full logo with the script "Waterville, Wa.", cut from the trail map. Used in the footer |
| `favicon.png` | Browser tab icon: the crest on a gold badge |
| `apple-touch-icon.png` | Home screen icon for phones (180 x 180) |
| `README.md` | This file |

Live preview: https://ajmcallister27.github.io/badger-mountain-ski-hill/

## Logo and colors

The logo comes from the crest in the upper left of the hill's trail map. It was cut
from the full-size map file (crop at about x 3384–3968, y 310–841 of the 15800 x 7024
image) and the white card behind it was made transparent.

The colors of the page come from the same map and logo:

| Color | Hex | Where it comes from |
| --- | --- | --- |
| Gold | `#c8b25c` | Map panel frames and headers |
| Deep teal | `#2f5b58` / `#1e3f3d` | Shield behind the skier |
| Dark red | `#8a2a20` | Border of the crest |
| Cream | `#f7f4ea` | Ribbon under the crest |
| Olive | `#b9bd8a` | Banner under the crest |

Panel boxes (snow card, weather box, trail map frame) copy the map's look: gold
header band, dark outline and a small flat shadow. Headings use the Fraunces font;
body text uses DM Sans.

## Where the facts come from

- **Old site** (nwwintersportsman.com/BadgerMt): hours, season, prices, lifts, rules,
  contact links, donation address.
- **Trail map** ("ski map map FINAL(2).jpg", sent by Steve Hickman on Dec 24, 2026):
  summit 3,493 ft, lodge 3,137 ft, A Hill T-Bar base 3,148 ft, B Hill top 3,324 ft,
  hills A, B, C, D and Bunny with beginner / intermediate / expert ratings, sledding
  hill, Back Trail (1/2 mile), Vista Hut upper parking, snowmobile parking, X-country
  skiing and snowshoeing, 1/4 mile from lower parking to the lodge, Badger Mtn Rd
  (12% grade), 4 miles to Waterville, 18 miles to East Wenatchee, the ski hill timeline
  (1939–2002), and the map credits: drone photo by Chad Clements, map compiled by
  Darrin Nelson, March 2023.
- **Vertical drop** (356 ft) is summit 3,493 ft minus lodge 3,137 ft.
- **Weather panel:** the numbers are read from the lodge weather cam image
  (http://www.nwwintersportsman.com/lodgeweather.jpg) at the time of the mockup
  (Dec 24, 2026, evening). The image changes every 5 minutes, so the typed numbers in
  the page are only a sample; update them or find a way to read the image live.

## Things to check with Steve

- **Established year:** the old page says 1938, but the trail map says "Established
  1939" and its timeline starts in 1939. The mockup now uses **1939**. Please confirm.
- **A Hill rating:** the map shows a blue square (intermediate) on the lower A Hill
  and a black diamond (expert) near the top. The page says "Intermediate, expert at
  the top".
- **Email / phone on the site:** the page still shows the old hill email
  (skibadgermtn@gmail.com) and phone (509) 888-6900. Steve wrote from
  nwwsportsman@gmail.com, gave 509-668-8206 as his phone, and said the hill owns
  skibadgermt.com, hosts the site on his LocalTel server, and edits with Dreamweaver 4.
- **Weather readings:** the weather panel shows typed numbers from the cam image. Ask
  Steve if the station data is available some other way (a text feed) so the page can
  load live numbers instead.
- **Map file:** the full-size original (15800 x 7024, 11 MB) is also saved in the
  volunteer's Google Drive as "Badger Mountain Ski Hill trail map (original).jpg".
  For the real site, host the map on the hill's own server or in this repo.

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
