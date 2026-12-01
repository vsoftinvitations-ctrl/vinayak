CHITHRAM · ചിത്രം — Photography Portfolio
==========================================

"Stories captured through my lens."

A self-contained website: plain HTML, CSS and JavaScript (all inside index.html),
with every photograph, font, logo and illustration stored locally in assets/.
No internet connection, framework, backend or installation is needed.


HOW TO OPEN IT
--------------
Option 1 — just double-click
  1. Extract CHITHRAM_Photography_Portfolio.zip
  2. Open the CHITHRAM_Photography_Portfolio folder
  3. Double-click index.html (opens in Chrome, Edge, Safari or Firefox)

Option 2 — local server (recommended; behaves exactly like a real website)
  Open a terminal / command prompt inside the CHITHRAM_Photography_Portfolio folder and run:

      python3 -m http.server 8000          (Windows: py -m http.server 8000)

  then visit  http://localhost:8000  in your browser. Press Ctrl+C to stop.

To publish online, upload the whole folder as it is (e.g. GitHub Pages, Netlify
drag-and-drop, or any web host). All paths are relative.


WHAT'S ON THE PAGE
------------------
1. Landing — full-screen hero photograph (original/part1/frame-156.webp, the
   sandstone rooftops under a wide sky — shown at its full original resolution)
   with the CHITHRAM logo, the tagline "Stories captured through my lens." and:
     "Every frame captures a moment, a place or a feeling worth remembering."
     "An independent collection of photographs captured using the Google Pixel 7
      and iPhone 17."
   The logo and all words sit in the open sky so the city below stays clear.
2. The Village — an original illustrated map: an isometric heritage village rising
   out of an antique paper map. Seven places hold the seven collections:
       The Temple ........ Architecture
       Banyan Grove ...... Nature
       Market Lane ....... Street Photography
       Courtyard House ... People & Portraits
       Ferry Ghat ........ Travel
       Lookout Hill ...... Landscapes
       Potters' Yard ..... Details & Textures
   Desktop: hover a marker for a preview card, click to jump to that collection.
   Phone/tablet: tap a marker for the preview, tap "View collection" (or the
   marker again) to jump. On narrow screens the map can be dragged sideways.
3. The Collection — 140 photographs in an asymmetric editorial collage with
   category filters, including a "Black & White" filter (36 photographs: the 29
   monochrome photographs plus the 7 that have a monochrome edit, which are shown
   in their black & white version there). "All" opens with ten black & white
   photographs, followed by the rest of the collection. Hover (or tap once on a phone) to lift a photograph; click
   (or tap again) to open the lightbox: previous / next, arrow keys, Escape,
   click outside or swipe down to close, swipe left/right on touch screens.
   Seven photographs exist as colour + monochrome edits — the lightbox shows a
   Colour / Monochrome switch for those.
4. Footer — CHITHRAM, ചിത്രം, "Every photograph holds a story.", camera credit,
   contact (Photography by Vinayak · vinayakhow@gmail.com · +91 7510827167 —
   tapping the email opens a new mail, tapping the number dials it on a phone),
   back-to-top. A small back-to-top button with a scroll-progress ring also
   appears while scrolling.


FOLDER STRUCTURE
----------------
index.html                     the whole site (HTML + CSS + JavaScript)
README.txt                     this file
assets/
  logo/
    chithram-logo-black.png    official logo, black, transparent background
    chithram-logo-white.png    official logo, white, transparent background
    chithram-watermark-black.png / -white.png   smaller copies used as watermarks
  fonts/Cormorant/             the supplied Cormorant family (TTF, plus WOFF2 web
                               copies of the variable fonts) and its OFL licence
  photos/
    original/part1/            all 109 photographs from "photos 1" — untouched
    original/part2/            all 49 photographs from "photos 2" — untouched
    display/<category>/        optimised WebP copies, 640 px and 1280 px wide,
                               sorted into architecture, nature, streets,
                               portraits, travel, landscapes, details
    INVENTORY.txt              every original file: category, gallery status,
                               duplicates, mono/colour pairs, watermark placement
  map/village-map.svg          the village map illustration (vector)
  icons/                       favicon, touch icon, the seven marker icons (SVG)

Image loading: the collage loads 640/1280 px display copies lazily (responsive
srcset). The lightbox shows the 1280 px copy instantly and then swaps in the
full-resolution original.


THE LOGO
--------
The supplied logo files were design files (HTML mock-ups). They were rendered
exactly as designed — ചിത്ര with the anusvara drawn as a lens aperture, and
CHITHRAM beneath — into high-resolution transparent PNGs. Proportions are
unchanged. The white version sits over the hero sky; the black version is used
on light backgrounds (header, map cartouche).


WATERMARKS
----------
Every gallery photograph — and the same photograph in the lightbox and in the
map preview cards — carries a small CHITHRAM watermark. It is an HTML overlay:
the original photo files are never modified.

How positions were chosen: a script analysed each photograph (face detection,
plus a search for the calmest, least detailed corner, preferring the bottom
corners), and picked a black or white logo from the brightness under it. Every
result was then reviewed by eye, and 9 photographs were placed manually so that
the mark stays off faces, the main subject or architectural detail.

To change watermarks, edit the configuration near the top of the <script> in
index.html:

  const WATERMARK = { size: 0.20, margin: 0.035, opacity: 0.62, lightboxSize: 0.14 };
      size / lightboxSize : logo width as a share of the photo's SHORT side
      margin              : gap from the edges, same unit
      opacity             : 0–1

  Each entry in PHOTOS has  "wm":{"pos":"br","tone":"light"}
      pos  : bl  br  bc  tl  tr  tc   (bottom-left, bottom-right, bottom-centre, top-…)
      tone : "light" = white logo,  "dark" = black logo


EDITING CATEGORIES / ADDING PHOTOGRAPHS
---------------------------------------
Each photograph in PHOTOS (inside index.html) looks like:
  {"id":"p2-118","cat":"architecture","w":2000,"h":1125,
   "src":"part2/frame-118.webp","wm":{"pos":"tl","tone":"dark"}}
  - "cat" is one of: architecture, nature, streets, portraits, travel, landscapes, details
  - display copies are expected at assets/photos/display/<cat>/<id>-640.webp
    and <id>-1280.webp; "src" is the original under assets/photos/original/
  - optional: "feature":1 (wide tile), "inset":"left"|"right" (inset tile)
  - "bw":1 marks a black & white photograph (shown under the Black & White filter)
If you move a photo to another category, move its two display files into the
matching folder too.


NOTES
-----
- Typography is the supplied Cormorant font only (loaded locally via @font-face).
  Small functional labels use the device's own system sans-serif.
- No captions, titles or locations were invented — photographs show their
  category only. Place names on the map belong to the illustration.
- The word ചിത്രം written as text in the footer uses the device's Malayalam
  font (all modern phones and computers include one); everywhere else it
  appears inside the logo image.
- Respects "reduce motion" settings; keyboard accessible (Tab, Enter, arrows, Esc).
- Tested in Chromium at 360, 390 and 430 px phone widths, 844 px phone
  landscape, 820 px tablet, 1280 / 1440 / 1920 px desktop — no horizontal
  scrolling, no console errors, no missing files.
