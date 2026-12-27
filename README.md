# Sitewala — static site (deploy bundle)

Static, no build step. Upload these files as-is to the root of a repo and turn on GitHub Pages
(branch main, folder /). No server, no environment variables.

## Files
- index.html — landing page (service pitch + gallery of all 36 demos)
- dental.html, physio.html, gym.html, restaurant.html, salon.html, coaching.html — 6 layouts each

Each niche file holds 6 complete variants; `#1`..`#6` selects one (dental.html#3).
`?pick=1` shows the style switcher bar (the gallery links use it); without it the page reads as a normal site.
Inside an iframe (as on the gallery) the switcher hides itself.

## Rebuilding (only if copy changes)
Dependency-free Python: skins.py (6 palettes/layouts), content.py (niche copy), render.py (CSS + section engine),
build.py (writes niche files), landing.py (writes index.html). Run `python3 build.py && python3 landing.py`.

## Motion
Scroll-reveal and the hero gradients are CSS transform/opacity only, driven by one inline IntersectionObserver
(no library, no new request). `prefers-reduced-motion: reduce` turns all of it off and shows content immediately.
Content is never hidden if JS fails (reveal styles only apply under `html.js`).

## Before going live
- Phone/WhatsApp in every CTA is +91 88784 30001 (wa.me/918878430001). Change OWNER_PHONE / OWNER_TEL / OWNER_WA
  in content.py and the same constants in landing.py, then rebuild.
- Leads: index.html has `var LEAD_ENDPOINT` — set it to the FastAPI URL (POST /leads, JSON
  {name,business,phone,niche,demo,page,ts}). The form POSTs there and also opens WhatsApp prefilled, so a lead is
  never lost even if the endpoint is down.
- Analytics: none on purpose. counter.dev is free but needs the owner's email to see a dashboard; the snippet
  goes just before </body> in index.html.
- Fonts load from Google Fonts; without them the page falls back to system fonts and still looks right.
