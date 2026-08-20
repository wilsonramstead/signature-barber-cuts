# Signature Barber Cuts — demo site

**Live:** https://wilsoninnovations.net/signature-barber-cuts/
**Repo:** https://github.com/wilsonramstead/signature-barber-cuts
**Wave:** 61 (pick 1) — Polk County · **WHALE: 4.7 from 282 reviews**
**Status:** DEMO — `noindex` is set. Remove it when the site goes live.

## Business (all facts from Google Business Profile, verified live via Places API at build time)

| | |
|---|---|
| Name | Signature Barber Cuts |
| Address | 403 Magnolia Ave, Auburndale, FL 33823 (Polk County) |
| Phone | (863) 224-0291 |
| Rating | 4.7 from 282 Google reviews (shown — ≥4.4) |
| Hours | Mon 9:00–6:00 · Tue–Wed 8:30–6:00 · Thu–Sat 8:30–9:00pm · **Sun closed** |
| Website | none (no `websiteUri` on GBP) |
| GBP primaryType | `barber_shop` |
| Place ID | `ChIJH6BTI1Jr3YgRzS72wofDsp8` |
| Business status | OPERATIONAL |
| GBP attributes used | wheelchair-accessible entrance / parking / restroom; credit, debit and contactless (NFC) accepted |

Every field above was re-pulled live from the Places API during this build and matched the wave-61
manifest exactly — phone, rating, review count, hours and the empty `websiteUri` all confirmed.

### Owner: UNKNOWN — deliberately not named anywhere on the site
Reviews name **barbers** (Pedro, Anabet/Anabel, Cristian) but never identify an owner, and no owner
name appears on the storefront. No owner is claimed, implied or invented. Per the build brief this
became the site's spine instead: **"Ask for your barber by name."** The `#chairs` section is built
from the named-barber roster, each card carrying only a verbatim review quote about that barber.
DESIGN.md's ban on owner-personality sections is respected.

### Anabet / Anabel — one barber, two spellings
Two different customers spell the same barber's name **Anabet** (Phillip H.) and **Anabel**
(Hotdog S.). They are almost certainly the same person, so she is listed **once** in `#chairs`,
under the spelling used in the quote on her own card. The other spelling appears only inside the
verbatim review in `#reviews`. The section note — "Names are printed exactly as customers spelled
them in their reviews" — covers the discrepancy honestly without asserting they are or aren't the
same person. **She is never listed twice.**

### Storefront signage checks (from the shop's own GBP photo #5)
- **Phone: NO phone number appears anywhere on the signage.** Nothing to contradict, so the site
  ships the GBP number `(863) 224-0291` only. Check passes by absence.
- **Address confirmed:** `403` is on the door — matches 403 Magnolia Ave.
- **`SENIOR $10 CUTS WEDNESDAY`** — a large, clearly legible sign on the fence out front. This is
  the one price on the site, and it is attributed on-page to the sign itself ("The sign on the fence
  out front reads…") with an explicit "call to confirm it's still running." No other pricing is quoted.
- **Old English "Barber Shop" window lettering, a lit BARBER SHOP box sign, a barber pole, and the
  Puerto Rican + American flags** hanging inside the glass — all visible, all used in the copy.

### ⚠ HOURS CONFLICT — worth a call with the owner (kept OFF the page)
The **door decal reads `Monday-Saturday 9:00am-6:00pm / Sunday Closed`**, but the **GBP listing says
Tue–Wed open 8:30am and Thu–Fri–Sat open until 9:00pm.** A second small decal on the door glass
appears to read **"BEFORE/AFTER HRS +$10"**, which would explain the later GBP closes as paid
after-hours appointments — but that decal is mirrored and only partly legible, so **it is not
claimed anywhere on the site.**

The page ships the **GBP hours** (the source of truth per house rules) and softens them with an
on-page note: *"Hours as listed on the shop's Google profile. Closing times can move, so it's worth
a quick call before a late-evening visit."* The door-decal discrepancy is documented here only.

**Pitch angle for Wilson:** "Your front door says 9 to 6, but Google says you're open till 9 on
Thursday, Friday and Saturday. Whichever one is wrong is costing you walk-ins." That is a real,
verifiable problem found in their own photos — a strong opener.

## Design

- **Tier 2 — Showpiece / Night Shift** (DESIGN.md lists barbers as Tier 2).
- **Palette claim: warm near-black `#0a0708` + deep burgundy `#3d101c`/`#551627`/`#7a1e33` +
  warm ivory `#f6eee2` with a sand `#e9c9a0` / rose `#c2415a` signal.** Straight off the manifest
  `palette_hint`, and it is literally their building: the red BARBER SHOP sign, the near-black
  painted brick and the ivory Old English window lettering. Deliberately distinct from:
  - wave-61 parallel sibling **gabys-barbershop** — charcoal / rich teal / warm sand, Gabarito + Onest
  - **vandyke-barbershop** — warm near-black + espresso / antique brass, Bodoni Moda + Commissioner
  - **matts-barbershop** — charcoal / slate + barber-pole red, Staatliches + Chivo
  - **prime-cutz-barbershop** — deep navy-black + chrome silver, Squada One + Inter
  - **lux-barber-studio** — aubergine / platinum, Marcellus + Figtree
- **Fonts: Anton (display) + Be Vietnam Pro (body)** — approved pair, per manifest. No barber
  sibling uses it.
- **Signature motif: the barber-pole diagonal stripe.** Taken from the real pole standing in their
  front window and carried through the brand mark, the eyebrow rules, the barber-name badges in
  `#chairs`, the ticker separators, the top accent on every service card, and a faint 45° stripe
  texture on the tinted bands. Radii are a soft classic 8px — deliberately unlike prime-cutz's
  2–4px machined corners.
- Living aurora (3 drifting burgundy blobs, simplified <700px) + film grain, Ken Burns hero,
  one-shot scroll reveals (`translateY(26px) scale(.975) blur(7px)`, `.8s cubic-bezier(.2,.7,.2,1)`,
  IntersectionObserver `rootMargin` bottom +12% with a momentum-scroll safety sweep). All motion is
  gated behind `prefers-reduced-motion`.
- Mobile header standard: brand ≤2 lines never clipped, call CTA flush right, icon-only ≤600px.
- **No fixed/sticky bottom mobile call bar** (banned 8/3). No contact form.

## Images — 100% the business's own listing, ZERO stock

**No Unsplash / stock photography is used anywhere on this site.** Nothing was downloaded from
Unsplash, so **this build contributes no Unsplash IDs to the global dedup pool.** Future waves
running the `websites/*/index.html` + `websites/*/README.md` + `templates/*/` grep will correctly
find none here. The corrected regex `(premium_)?photo-[0-9]+-[0-9a-zA-Z_-]{8,}` returns **0 matches**
against this repo. No phash comparison against the UNKNOWN self-hosted folders was required, because
no stock image entered the build.

All 9 images were pulled from the Signature Barber Cuts Google listing via the Places API
(`maxWidthPx=2400`), cropped, re-encoded with PIL to **≤350KB** each, and visually verified
against their alt text.

| File | Source | GBP attribution | Used for |
|---|---|---|---|
| `storefront.jpg` | GBP photo 5 | **Signature Barber Cuts** (own) | Hero background + og:image |
| `the-floor.jpg` | GBP photo 4 | Gaby Mancera (customer) | Gallery (wide) — the room |
| `design-nape.jpg` | GBP photo 3 | **Signature Barber Cuts** (own) | Gallery (tall) |
| `kids-fade.jpg` | GBP photo 0 | **Signature Barber Cuts** (own) | Gallery — cropped, see below |
| `fade-detail.jpg` | GBP photo 9 | **Signature Barber Cuts** (own) | Gallery — cropped, see below |
| `taper-long.jpg` | GBP photo 1 | **Signature Barber Cuts** (own) | Gallery |
| `design-top.jpg` | GBP photo 7 | **Signature Barber Cuts** (own) | Gallery (wide) — cropped, see below |
| `in-the-chair.jpg` | GBP photo 6 | **Signature Barber Cuts** (own) | "The room" feature split |
| `beard-taper.jpg` | GBP photo 8 | Susano Estevez (customer) | Visit split |

7 of 9 are the shop's own uploads; the other 2 are customer uploads to the same listing. The gallery
caption therefore claims **"comes from Signature Barber Cuts' own Google listing"** — not "the shop's
own camera roll" — so the provenance claim is exactly true.

**og:image is the storefront, not the interior.** DESIGN.md's rationale for og:image is that it is
"the DM link-preview bait" — and the owner recognises their own building instantly. The storefront is
also the hero background, so og:image and the hero are the same asset either way.

### Minors — three photos cropped, two excluded outright
Barbershop galleries are full of kids. Every image was checked at full resolution:
- `kids-fade.jpg` (GBP 0) — **cropped past the face**; only the fade, ear and back of the head remain.
- `fade-detail.jpg` (GBP 9) — **cropped past the face**; ear and fade only.
- `design-top.jpg` (GBP 7) — **cropped to the top of the head**; the barber's tattooed forearm, glove
  and the freehand design only. The child's face is entirely outside the frame.
- `the-floor.jpg` (GBP 4) — the seated young client mid-frame is **turned away from the camera**;
  verified at native resolution + 2× that no facial features are visible. Only the adult barber
  faces the lens. Kept.
- **EXCLUDED — GBP photo 2** (Gaby Mancera): a face-on close-up of a young boy in the chair.
  Identifiable minor, no usable crop. Not shipped.
- **EXCLUDED — the uncropped GBP photo 7**: face-on close-up of a small child. Only the face-free
  top crop is shipped.

## Content rules honoured

- **Rating shown: 4.7** (≥4.4 threshold) with the real 282 review count, in the hero trust chip,
  the reviews section, the ticker, the footer and JSON-LD `aggregateRating`.
- **Reviews are verbatim** (light normalisation only: emoji stripped, an "&" spelled out, a trailing
  " ." tidied — no wording changed). Attributed first name + last initial.
- **The chain-blessing review was NOT used.** Justin Golan's 5-star review ("God Bless You! May The
  Promise Of Heaven…") is real but says nothing about the business. Per the manifest caveat it is
  **not on the site in any form** — the other four reviews carry the section. No review card was
  fabricated; there are exactly four cards for four real reviews.
- **No invented facts.** No founding year, no email, no license numbers, no staff count, no prices
  beyond the photographed senior-Wednesday sign, no service invented. "Freehand designs" is claimed
  only because three of the shop's own photos show designs cut into the fade.
- **Bilingual framing is observational, not asserted:** the page says the two flags hang in the
  window and that one customer signed off "Gracias Pedro" — it does not claim staff are bilingual.
- Real phone in all display text, `tel:`/`sms:` links and JSON-LD. og: URLs absolute.
- Longhand padding on section shells. "Website by Wilson Innovations" footer credit.

## Verification

puppeteer-core + Edge, true 390px and 1440px, every screenshot inspected.

- **Zero horizontal overflow** at 390 / 1366 / 1440 (`scrollWidth === clientWidth` at all three).
- **Fold proof — full hero stack with NO scroll:**
  - 1440×900 → trust chip bottom at **697px** of 900 ✓
  - 1366×768 → trust chip bottom at **642px** of 768 ✓ (the ticker is visible too)
  - 390×844 → trust chip bottom at **710px** of 844 ✓
  All five hero elements (eyebrow → headline → sub → CTA pair → trust chip) sit above the fold at
  every size.
- Section-level shots captured and reviewed at both widths for `#chairs`, `#services`, the feature
  split, `#gallery`, `#reviews`, `#visit` and the footer.
