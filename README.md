# ingida AR poster: developer handoff

Point a phone at the ingida welcome poster and a 3D phone with the ingida app rises out of it. A ring of brand icons orbits above it, labels point at app features, and buttons for Instagram, TikTok, LinkedIn and Save Contact slide up at the bottom.

Live reference: https://kybroni.github.io/ingida-ar/ (add `?preview` to see it without a camera or poster)

---

## Get the code

Click the green **Code** button, then **Download ZIP**. Or: `git clone https://github.com/kybroni/Ingida-ar.git`

## What's in this repo

```
index.html                 all HTML, CSS and JS (about 380 lines, no build step)
targets.mind               compiled image target = "what the camera looks for" (the poster)
assets/screen.jpg          app screenshot shown on the 3D phone
assets/icons/*.png         the 5 orbiting brand icons (dine, stay, shop, explore, events)
assets/logo_ivory.png      logo used on the fallback tap screen
assets/target.jpg          poster image, only used by ?preview mode
fonts/DMSans.ttf           brand font for the labels
contact.vcf                contact card for the Save Contact button
ingida-ar-single-file.html   same page with every asset inlined (one 1.3 MB file)
poster.pdf                   the poster artwork the AR is matched to
```

## Tech

- **No framework, no build step.** Plain HTML and ES modules.
- **three.js 0.160**: 3D rendering. The phone is built in code (no 3D model file).
- **MindAR 1.2.5** (`mindar-image-three`): image tracking in the browser.
- Both load from `cdn.jsdelivr.net` through the import map at the top of `index.html`. The site must not block that domain. To self-host, `npm i three@0.160.0 mind-ar@1.2.5` and change the three URLs in the import map.

## How it works (flow)

1. The page loads and calls `startAR()`, which calls `runAR()`.
2. `runAR()` creates `MindARThree` with `imageTargetSrc: './targets.mind'` and starts the camera. The browser asks for camera permission once.
3. `buildExperience()` builds everything into a group attached to anchor 0 (the poster):
   - `buildPhone()`: rounded metal body, glass, screen (`assets/screen.jpg` plus a drawn status bar), Dynamic Island, camera bump, buttons
   - icon orbit (ring + 5 sprites)
   - callout labels and leader lines
   - contact shadow
4. When the camera finds the poster, `anchor.onTargetFound` runs `exp.show()`, which plays the rise-and-spin animation and fades in the labels, orbit and bottom buttons. `onTargetLost` hides them.
5. `update(time)` runs every frame: phone float and sway, orbit rotation, and leader lines re-attached to the moving screen.
6. If the browser refuses to open the camera without a tap, a full-screen logo appears. Tapping it retries.

Coordinates: the poster is 1 unit wide and 1.5 tall, centred at 0,0. +z points out of the poster toward the viewer.

## Things you'll most likely change (all in `index.html`)

| What | Where |
|---|---|
| Social links and buttons | the `<div id="bar">` block in the HTML (LinkedIn URL is a placeholder: `linkedin.com/company/ingida`) |
| Phone size and how far it pops out | `const BASE_Z = 0.80, PS = 1.55;` in `buildExperience()` |
| Phone position on the poster | `const PHONE_Y` near the top of the script |
| Label text and positions | `const callouts = [...]`: `[text, side (-1 left / 1 right), y, z, [u, v] point on the screenshot]` |
| Orbit size | `const ORX, ORZ` (radius); speed is the `t * 0.35` in `update()` |
| App screen | replace `assets/screen.jpg` (portrait screenshot, about 900px wide) |
| Contact card | `contact.vcf` |

## Changing the poster (important)

The camera recognises the poster by its exact artwork, and that's stored in `targets.mind`. **If the poster design changes, regenerate it:**

1. Export the new poster as a JPG/PNG, about 800–1000px wide.
2. Use MindAR's compiler (https://hiukim.github.io/mind-ar-js-doc/tools/compile), upload the image, and download `targets.mind`.
3. Replace `targets.mind` (and `assets/target.jpg` for preview mode).
4. If the poster's proportions change, update `CARD_H` (height ÷ width).

## Hosting / integrating

- It must be served over **HTTPS**. The camera is blocked on plain http and on files opened directly from a phone or desktop.
- **Static site / any host:** upload these files as a folder, e.g. `/ar/`, so it lives at `ingida.com/ar/`.
- **Next.js / React / Vite:** put these files in `public/ar/` and link to `/ar/`. The AR page is best left as its own route. It takes over the full screen and camera, so it doesn't sit well inside another component.
- **Website builders (Wix, Squarespace, Framer, Webflow):** they can't host the folder. Host it anywhere (it's already on GitHub Pages) and add a full-page embed:
  ```html
  <iframe src="https://kybroni.github.io/ingida-ar/" allow="camera; fullscreen; autoplay"
    style="position:fixed;inset:0;width:100%;height:100%;border:0"></iframe>
  ```
  `allow="camera"` is required.
- **One-file option:** `ingida-ar-single-file.html` is the same page with everything inlined, for platforms that only accept one file. It still needs HTTPS.

## Testing

- `?preview`: renders the scene over a virtual poster, with no camera needed (good for desktop).
- Real test: open the page on a phone, allow the camera, and point it at the poster (printed or on a laptop screen).
- Locally: `python3 -m http.server` in this folder, then open `http://localhost:8000/?preview` (localhost counts as secure, so the camera works there too).

The source is also in the GitHub repo `kybroni/Ingida-ar`. Ask Kybroni to add you as a collaborator.
