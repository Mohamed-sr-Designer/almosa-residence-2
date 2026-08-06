# الموسى ريزيدنس 2 — Almosa Residence 2

Bilingual (AR default / EN) single-page landing site for **Almosa Residence 2**, a 14-apartment
residential project in **Tuwaiq, south Riyadh**. Built on the same structure as `woroud-almosa`,
reskinned to the project's own navy / steel-blue / silver identity.

Owner: **مجموعة موسى بن عبدالعزيز الموسى وأولاده العقارية القابضة**
Exclusive marketer: **نفوذ للاستثمار العقاري** · Contractor: **تلاد للإنشاءات**

**Live:** <https://mohamed-sr-designer.github.io/almosa-residence-2/>

## Run it

```bash
node "almosa-residence-2/server.js" 4540
```

Then open <http://localhost:4540>. Also registered in the repo's `.claude/launch.json` as
`almosa-residence-2`.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole site — markup, CSS and JS inline, no build step |
| `assets/` | Logo variants, brand pattern, renders, interiors, floor plans, map |
| `server.js` | Zero-dependency static server with HTTP Range support |

## Brand

Taken from the supplied logo sheet (`RE LOGO 1.pdf`):

- Navy `#154579` · blue `#1074a5` · silver `#9f9f9f`
- Logo = **M monogram** + AR/EN wordmark + the "2" + the tagline **رفاهية الحياة**
- Fonts: AR **Cairo**; EN **Jost** (display) + **Outfit** (body)
- Latin numerals throughout, matching the project profile
- **Light theme is the default**; dark navy is the alternate (`localStorage.ar2-theme`).
  The header, hero, mobile menu and loader stay dark in both themes.

## Sections

hero → المشروع → الشقق → استعرض المخططات (A/B/C + الموقع) → جدول الشقق →
المواصفات والمزايا → الضمانات → لماذا الموسى ريزيدنس 2 → المعالم القريبة →
المعرض → تواصل + modal + footer.

The **unit schedule** is rendered from a `UNITS` data array in the inline script rather than
static markup, so the language toggle only has to re-run one function. All 14 apartments come
straight from the profile's apartment data sheet — areas 126.87 – 167.61 m², private shared areas
41.69 / 93.20 / 94.48 m². It is laid out as **cards grouped by floor** rather than a wide table,
which needed ~800 px of horizontal scroll on a phone.

The **gallery** is the client's own site photography of the finished building (10 shots), not the
brochure renders. The slides are landscape to match the 3:2 source frames.

## Assets

`photo-1..10.jpg` are the client's site photographs. Everything else is extracted from the two
supplied PDFs by `portfolio/scripts/_almosa2-assets.mjs` (pdf-to-img + sharp — the system
`pdftoppm` is still unavailable on this machine):

- The **logo** is keyed off its white artboard by distance-from-white plus an un-mix, so the edges
  keep their true ink instead of going milky. `logo-light.png` re-inks it the way the official
  reversed lockup does: neutral greys → silver, blue ink → white.
- Renders, interiors, floor plans and the location map are cropped from the profile spreads.

Some extracted crops are no longer referenced by the page (the brochure interiors the gallery used
before the site photography arrived). They are left in `assets/` as a ready set if a section needs
imagery later; re-running the script regenerates them all.

## Known gotchas

- `1/أ` mixes a digit with an Arabic letter, so bidi flips it to `أ/1` unless the cell is wrapped
  in `<bdi dir="ltr">`. Same for numeric ranges like `126 – 167` — the en-dash is neutral and
  reverses the range in RTL.
- `applyLang` sets `innerHTML` from the `data-ar` / `data-en` attributes, so any markup inside a
  range (the `<bdi>` wrappers) has to be duplicated inside the attribute too.

## Deployment

Published from `main` (root) by the plain GitHub Pages branch build — no workflow.

If Pages ever refuses to publish (`Page build failed.` with no detail, or an Actions
`deploy-pages` step stuck at `deployment_queued`), tear the site down and re-create it rather
than debugging the build:

```bash
curl -X DELETE https://api.github.com/repos/OWNER/REPO/pages -H "Authorization: Bearer $TOKEN"
```

then re-create it with `{"source":{"branch":"main","path":"/"}}`. Expect a few minutes of `503`
while the CDN provisions — that is progress, not a failure.

## To do before launch

- The two forms are client-side success only — see the `TODO` marker in the inline script.
- Only the unified number `920029555` appears in the project profile; the floating action is a
  **call** button, not WhatsApp. Swap it if a direct WhatsApp line is provided.
- The profile lists **مشروع القدية** at 15 min; the brief said **القرية النجدية**. The site follows
  the brief — confirm which is correct.
