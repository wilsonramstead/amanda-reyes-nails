# Amanda Reyes Nail Artist — demo site

Single-page demo built by Wilson Innovations. Not the client's live site; `noindex` is set
in the `<head>` and must be removed before any real launch.

- **Slug:** `amanda-reyes-nails`
- **Wave:** 68 (entry index 2)
- **Built:** 2026-08-21
- **Live demo:** https://wilsoninnovations.net/amanda-reyes-nails/
- **Tier / treatment:** Tier 2 — **LIGHT GLOW** (aurora blob field + film grain + glass cards +
  gradient fills, all `mix-blend-mode: multiply` on a light canvas). Sixth light-glow build,
  after salon-on-the-park, custom-by-alvarez, mosa-nail-studio, dominican-glow-beauty and luciano.

## Palette & type

Blush-linen canvas (`#FDF6F5`) with **rose quartz** (`#D79BA8` / deep `#6E2C4C`) and
**soft gilt** (`#C9A265`) as the aurora and gradient accents. Deliberately distinct from
mosa-nail-studio (pearl + lilac/champagne — no lilac appears here), dominican-glow-beauty
(golden-hour amber over rose) and rosies-nails (dark shell-pink/raspberry, no glow treatment).

Display **EB Garamond**, body/UI **Karla** — a pairing not used by any known sibling build.

## Provenance

All business facts come from the wave 68 manifest entry (sourced from the Google Business
Profile listing). Nothing on the page is invented.

- **Business:** Amanda Reyes Nail Artist — solo nail artist, owner **Amanda Reyes**
  (the business is her full name)
- **Address:** 645 E Alexander St, Suite 12, Plant City, FL 33563 — a commercial suite,
  no address-privacy concern
- **Phone:** (833) 257-6475
- **Rating:** 5.0 from 25 Google reviews (top five reviews verified all 5-star)
- **Hours:** Tue–Thu 9:00 AM – 5:00 PM · Fri–Sat 9:00 AM – 7:00 PM · Sun & Mon closed
- **Existing website:** none

### ⚠️ Phone number — verify on the call

The GBP listing publishes a **toll-free (833)** number for a solo nail studio, which is unusual.
It is shipped here exactly as GBP lists it — no local number was swapped in or invented.
**On the outreach call, confirm (833) 257-6475 actually rings Amanda** before the demo goes
anywhere near a client-facing context.

### Review usage

Five Google reviews were available. Quotes are verbatim excerpts, attributed first name +
last initial, with no dates and no fabricated quote cards. Trailing emoji were dropped from
two quotes; no wording was changed. The 5.0 / 25 aggregate appears as plain stat tiles and a
rating chip — never styled as a quotation.

## Images

Unsplash, hot-linked, checked against every ID already used across `websites/*/index.html`,
`websites/*/README.md` and `templates/*/index.html` before download and again before commit —
zero overlap. No `premium_photo-` assets. Each image was viewed and matched to its alt text.

| Photo ID | Used for |
| --- | --- |
| `photo-1772322586649-fc11154e76b9` | Hero + OG/Twitter image — short square nails in soft matte pink |
| `photo-1782787231430-940b0f5c39a2` | Natural-nails section — pearl-nude nails on a wooden rail |
| `photo-1779398342597-d3d45ce583d3` | Your-design section — pastel multi-color manicure |
| `photo-1779988243167-5598fc33045f` | Visit section — rack of polish bottles in rose and coral |
| `photo-1775500835259-d3b3f6d6e2f2` | Meticulous section — manicure tools on a linen towel |

## Build notes

- Self-contained single file: inlined CSS and JS, no build step, no local assets.
- Mobile-first: H1 holds to two lines at 390px, no horizontal scroll, all tap targets ≥44px.
- **No bottom call bar.** Calls run through the sticky header CTA, the hero, the visit block
  and the closing card.
- Scroll reveals are JS-gated (`html.js`) and honor `prefers-reduced-motion`; with JS off
  every section renders fully.
- `NailSalon` JSON-LD with address, hours and aggregate rating.
- Exactly one footer credit linking to https://wilsoninnovations.net.
