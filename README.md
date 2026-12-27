# Sitewala — static site (deploy bundle)

Static, no build step needed. Upload these files as-is to the root of a repo and turn on GitHub Pages
(branch main, folder /). Nothing else is required: no server, no environment variables.

## Files
- index.html — the landing page (service pitch + gallery of all 30 demos). Start here.
- dental.html — 6 dental layouts
- physio.html — 6 physio / diagnostics layouts
- gym.html — 6 gym layouts
- restaurant.html — 6 restaurant layouts
- salon.html — 6 salon layouts

Each niche file holds 6 complete variants; `#1`..`#6` selects one (e.g. dental.html#3).
`?pick=1` shows the style switcher bar (the gallery links use it); without it the page looks like a normal site.
Opened inside an iframe (as on the gallery) the switcher is hidden automatically.

## Rebuilding (only if content changes)
Source is three Python files (no dependencies): skins.py (6 palettes/layouts), content.py (niche copy),
render.py (CSS + section engine), build.py (writes the niche files), landing.py (writes index.html).
Run `python3 build.py && python3 landing.py`, output goes to dist/.

## Before going live
- The phone/WhatsApp number in every CTA is +91 88784 30001 (wa.me/918878430001). Change it in content.py
  (OWNER_PHONE / OWNER_TEL / OWNER_WA) and in landing.py, then rebuild.
- Leads: index.html has `var LEAD_ENDPOINT = "";`. Set it to the FastAPI URL (POST /leads, JSON
  {name,business,phone,niche,demo,page,ts}) and the form will POST there as well as opening WhatsApp.
  With it empty, every lead still reaches WhatsApp with all fields prefilled — nothing is lost.
- Analytics: intentionally none. If one is wanted later, counter.dev is free but needs a signup with the
  owner's email to see the dashboard; the snippet goes just before </body> in index.html.
- Fonts load from Google Fonts. Without them the page falls back to system fonts and still looks correct.
