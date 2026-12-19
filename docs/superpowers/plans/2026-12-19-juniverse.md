# Juniverse Invitation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a scroll-through 3D grand opening invitation for the Juniverse kidswear shop. It runs from a starry sky to the ribbon cutting, through the boutique and the shared duas, to a balloon release.

**Architecture:** One static `index.html`, copied from the Nikah invitation's engine. The engine pieces it keeps:
- the CONFIG/D fill, chapter rail, `measure`/`tick`/`put` and the `?at=` hook
- the hero zoom (`@property --x` with the scroll timeline)
- KEYS/`pose`, the TOD table, `tex()`, `bake()`, the `size()` guard, the warm-up render and the adaptive pixel ratio
- the dua client, reader and name tags

On top of that it gets a new 3D world and new copy. `api/duas.js` (Vercel function, Upstash REST) stores duas under `juniverse:` keys. `duas.html` is the owners' private page.

**Tech Stack:** three.js r169 (importmap from jsDelivr), EffectComposer with UnrealBloom, plain DOM/CSS, Node 25 `node:test`, and Playwright for checking in a phone-sized browser.

**Spec:** `docs/superpowers/specs/2026-12-19-juniverse-design.md`

**Engine source:** `c:/Users/Administrator/OneDrive/Desktop/invitation/index.html`, plus the `api/duas.js`, `duas.html` and `test/duas.test.js` in the same repo.

## Global Constraints

- **Chapters, locked before any 3D tuning.** Index · id · `data-name` · height:
  - 0 `sky` · "Bismillah" · 210vh pin
  - 1 `shop` · "The shop" · 220vh pin
  - 2 `ribbon` · "The ribbon" · 260vh pin
  - 3 `verses` · "The verses" · 240vh pin
  - 4 `inside` · "Inside" · 320vh pin
  - 5 `hosts` · "The hosts" · 240vh flow
  - 6 `day` · "Opening day" · 260vh flow
  - 7 `visit` · "Visit us" · 220vh flow
  - 8 `duas` · "Your duas" · 220vh flow
  - 9 `finale` · "Balloons" · 280vh pin
- **`sky` stays 210vh.** The CSS `animation-range:16.8vh 96.6vh` and `sm(.08, .46, pl(0))` both assume it.
- **CONFIG:**
  - `brand: 'Juniverse'`
  - `owners: ['B. Mohamed Thanveer', 'B. Mohamed Musthaq']`
  - `start: '2026-12-25T10:00:00+05:30'` and `end: '2026-12-25T13:00:00+05:30'`, both marked placeholder in a comment
  - `venue: 'Juniverse Kidswear'`
  - `address: ''`
  - `mapUrl: 'https://share.google/SnM1sw8qAcuIY9yXE'`
  - `whatsapp: '919080946789'`
  - `tagline: 'Little icons, limitless style'`
- **Quoted Arabic and English.** Copied verbatim from the spec's "Quoted texts" section. Never retyped.
- **Palette and fonts.** Exactly as in the spec's "Look" section.
- **No wedding words.** `grep -niE "nikah|couple|bride|groom|masjid|mosque|wedding|beloved|families|lantern"` over the repo must return nothing, except "lantern" in code comments taken over from the engine.
- **Never trap scrolling.**
  - Every overlay that can receive touch has `touch-action:pan-y`.
  - Only the scratch canvas, which is at most 300×170 CSS px, uses `touch-action:none`.
- **Phone budget at 390×844 with 4× CPU throttle:**
  - `renderer.info.render.calls` ≤ 140 in every chapter
  - median frame ≤ 25 ms
  - no shader compiles after the loader hides
- **Assets.** Only `logo.jpg`. Never the reference photo. No licensed characters.
- **Redis keys.** `juniverse:duas` (hash), `juniverse:rate:<ip>` (counter).

## Review Focus

1. **A guest scrolls past the ribbon without tapping.** The ribbon must cut itself and the doors open, so nobody is stuck. Test in Task 3: `?at=2.7`, then `S.cut > 0`.
2. **A swipe starts on the scratch tag.** Scrolling must still work around it, and the date must reveal itself on scroll-past. Test in Task 2: `?at=6.85`, then `#tag` has class `shown`.
3. **The dua storage isn't connected yet**, as in a static preview or before the Vercel setup. Then the dua stays on the phone and the WhatsApp button appears. Test in Task 5: on the static server, after submit, `#duaWa` is not hidden.
4. **A guest types HTML or right-to-left text as their name or dua.** It must show as text only. Test in Task 5: name `<img src=x onerror=alert(1)>`, then no `img` appears inside `#tags` or `#reader`.
5. **The same Upstash store is connected to both sites.** Juniverse must never read or delete the Nikah duas. Test in Task 1: every key sent to Redis starts with `juniverse:`.

---

### Task 1: Repo scaffold and dua storage

**Files:**
- Create: `api/duas.js` (copy of the engine's, with prefixed keys)
- Create: `duas.html` (owners' page, rebranded)
- Create: `test/duas.test.js` (copy, plus a prefix test)
- Create: `.gitignore` (`.playwright-mcp/`, `node_modules/`), `.vercelignore` (`docs/`, `test/`, `.playwright-mcp/`), `README.md`

**Interfaces:**
- Produces:
  - `GET /api/duas` returns `[{id, name, text, t}]`, newest first, at most 300
  - `POST {name, text}` returns the saved dua
  - `DELETE ?id=` with header `x-key`
  - `GET ?admin=1` with `x-key`
  - Status codes: 503 when storage is not connected, 500 when it can't be reached

- [ ] **Step 1: Write the failing test.**
  - Add `test('every Redis key is under juniverse:')` to `test/duas.test.js`.
  - Wrap the existing in-memory `fetch` stand-in to record each command's key argument.
  - Run one POST, one GET and one admin DELETE.
  - Assert `keys.every(k => k.startsWith('juniverse:'))` and `keys.length > 0`.
- [ ] **Step 2: Run the test and see it fail.** `node --test`. Expected: the new test fails, because keys are `duas` and the rate key is unprefixed.
- [ ] **Step 3: Prefix the keys.** In `api/duas.js` use `const K = 'juniverse:'`, with keys `K + 'duas'` and `K + 'rate:' + ip`. Change no other behaviour.
- [ ] **Step 4: Run the tests and see them pass.** `node --test`. Expected: 6 pass, 0 fail.
- [ ] **Step 5: Rebrand the owners' page and write the README.**
  - **`duas.html`:** the title becomes "Duas for Juniverse" and the heading text matches. Same `#key` flow, text-only rendering and Delete confirm.
  - **README:** what the site is, the CONFIG fields, preview, Vercel deploy, "Switch on the shared duas" (Upstash, `ADMIN_KEY`, redeploy, owners' page URL), and personal links (`/#Name` fills the dua name).
- [ ] **Step 6: Commit** with message "Dua storage under juniverse: keys; owners' page; README".

### Task 2: Page shell: chapters, copy and interactions (no 3D yet)

**Files:**
- Create: `index.html`. Copy the engine's `<head>`, CSS structure and classic script, then replace the content. Leave the module script empty for now.

**Interfaces:**
- Consumes: the Task 1 API.
- Produces: fields on `window.S` that the 3D module reads:
  - `g` (chapter index + progress)
  - `p`
  - `cut` (seconds timestamp when the ribbon was cut, 0 before)
  - `wave` (balloon release timestamp)
  - `done`
  - `duas` (`[{id?, name, text}]`)
  - `fresh` (a just-sent dua)
  - `read(items, title)`
  - `reduced`

  It also produces element `#tags` for the name buttons.

- [ ] **Step 1: Write the check script.**
  - The file is `.playwright-mcp/shell.js`.
  - It opens `http://localhost:8765/` at 390×844 (mobile, touch). It also opens `?at=2.7`, `?at=6.85` and `?at=9.5`.
  - It asserts:
    - The chapter `data-name`s equal the locked list.
    - `document.title === 'Juniverse Grand Opening'`.
    - At `?at=2.7`, `S.cut > 0`.
    - At `?at=6.85`, `#tag` has class `shown` and `#count` has 4 cells.
    - At `?at=9.5`, `S.wave > 0`.
    - There are no page errors.
    - The wedding-word grep over `index.html` is empty.
- [ ] **Step 2: Run the script and see it fail.** Start `serve.js` from the scratchpad on 8765 and run the script. Expected: failures, because `index.html` doesn't exist yet.
- [ ] **Step 3: Write the markup and CSS for every chapter, using the spec's copy.**
  - **Fonts.** Fredoka for headings, Nunito for body text, Amiri for Arabic. Use the palette variables `--lav`, `--lav2`, `--night`, `--cream`, `--blush`, `--butter`, `--mint`, `--sky`.
  - **Hero card.** A rounded arch (not pointed), with a CSS dotted bead outline (`radial-gradient` dots along the border). It holds:
    - the Bismillah and its translation
    - `<img src="logo.jpg">` with `mix-blend-mode:screen`, `width:min(78%,340px)`
    - "Grand Opening" and the date line
    - an "Open the invitation" button that goes to `shop`
  - **`ribbon`.** A button `#snip` labelled "Cut the ribbon" with a gold scissors SVG. Hide it once cut. After the cut, the caption `#door` fades in with Al-Isra 17:80.
  - **`verses`.** `#v1`–`#v4`: the two ayat (Arabic and English) with the fade logic copied from the engine.
  - **`inside`.** Four captions `#n1`–`#n4`, each faded in over its own quarter of `pl(4)`: "Tiered ruffle dresses", "Gingham, stripes & smocked sets", "Knit cardigans & dungarees", "Bucket hats, toys & little treasures".
  - **`hosts`.** Two `.swing` tags (lavender card, eyelet, string), each with a name from CONFIG, and the salam line. Each tag swings in as `--u` goes from 0 to 1, exactly like the engine's family scrolls, with the same tap fallback.
  - **`day`.**
    - `#tag` holds the date text and a `<canvas id="foil">` (≤ 300×170) on top, painted with lavender foil and "Scratch me ✦".
    - Scratching uses pointer events with `destination-out`. At 45% cleared, add `.shown`.
    - The `#reveal` button adds `.shown`, and so does reaching `pl(6) > .55` or reduced motion.
    - `.shown` hides the canvas and shows the countdown `#count` (engine `countdown()`) and `#gcal` (engine calendar link, title "Juniverse Grand Opening").
    - The countdown's end text is "Alhamdulillah, Juniverse is open!"
  - **`visit`.** Venue name, address (hidden while empty) and `#vlinks`: "Open in Google Maps" and "WhatsApp us" (`https://wa.me/919080946789`).
  - **`duas`.** The engine's form. Lead text: "Write a dua for Juniverse. It floats in front of the shop as a balloon with your name on it. Tap any balloon to read its dua." Button "Release a balloon". WhatsApp fallback "Send it to the owners". Reader title "A dua for Juniverse".
  - **`finale`.** `#releaseAll` "Release the balloons", then `#close` with:
    - the Sahih Muslim 2042 dua (Arabic and English)
    - the logo
    - the tagline
    - "With love, B. Mohamed Thanveer & B. Mohamed Musthaq"
    - a "Back to the start" button
  - **Remaining copy.** Title "Juniverse Grand Opening", meta description, footer "Made with love for the grand opening of Juniverse."
- [ ] **Step 4: Write the `tick()` mapping.**
  - Hero zoom, as in the engine.
  - `S.cut ||= now` when `#snip` is clicked, or when `pl(2) > .55`.
  - `#door --a = sm(.05, .2, time since cut)`.
  - The verse fades over `pl(3)`.
  - The inside captions.
  - The hosts' `--u` over `pl(5)`.
  - Auto-reveal at `pl(6) > .55`.
  - `S.wave ||= now` when `last && p > .3` or `#releaseAll` is clicked.
  - `#close --a`, as in the engine.
  - `S.duasIn` on entering `duas`.
  - The `#Name` hash fills `#dname`.
- [ ] **Step 5: Run the check script and see it pass.** Expected: every assertion passes and the errors list is empty, except the `/api/duas` 404 on the static server.
- [ ] **Step 6: Commit** with message "Invitation pages: chapters, ribbon, scratch reveal, hosts, visit, duas form, finale copy".

### Task 3: 3D, part 1: sky, street, shop front, ribbon and doors (g 0–3)

**Files:**
- Modify: the module script in `index.html`, carrying over the engine's renderer, composer, `tex`, `bake`, sky shader, stars, TOD, KEYS/`pose`, pointer, `size`, warm-up and the quality loop.

**Interfaces:**
- Consumes: `S.g`, `S.cut` and `S.reduced` from Task 2.
- Produces:
  - `shop` (Group, facade at z = 0 facing +z, street at z > 0)
  - `doors` (`[[mesh, side]]`, sliding on x)
  - `confetti` (InstancedMesh)
  - `KEYS` entries for 0–3.2
  - the constant `FRONT = new THREE.Vector3(0, 0, 6)` (where the dua balloons tie up)

- [ ] **Step 1: Extend the check script with a 3D check.**
  - For each of `?at=` 0.2, 1.5, 2.3, 2.8 and 3.3, wait for the loader and 3 s.
  - Record `renderer.info.render.calls` through `window.R = renderer`.
  - Assert ≤ 140 calls and no page errors.
  - Save a screenshot for each to `.playwright-mcp/j-<at>.png`.
- [ ] **Step 2: Run the check and see it fail.** Expected: `window.R` is undefined, because there's no 3D yet.
- [ ] **Step 3: Build the sky, planets and street.**
  - **Sky.** TOD rows for g 0 (night violet `#1b1340` / `#3a2a78`) and 1.3 onwards (dusk: top `#2b1d5c`, horizon `#e7a7cf`). Stars as in the engine.
  - **Planets.** A ringed lavender planet: sphere r 60 plus a ring of 80–120 at about (−260, 330, −700). Two small planets: blush r 18, mint r 12.
  - **Ground.** A paved plaza texture and a pavement kerb.
  - **Neighbours.** Two plain pastel buildings, cream and baby blue, at x = ±26.
  - **Street.** Four lamp posts (`MeshBasicMaterial` warm globes) and two potted trees (the engine's `tree()` on a planter box).
- [ ] **Step 4: Build the shop front, from `wallGeo` arches with `k = .5` for round tops.**
  - A facade 24 wide × 10 high, lavender `#b98fd8`.
  - Two display arches 6 × 6.5. Inside each: an emissive warm interior plane. Task 4 hangs the garments in them.
  - Bead lights along each arch: one InstancedMesh of small spheres, warm `MeshBasicMaterial`.
  - A striped scalloped awning, painted texture on a curved plane.
  - A signboard: a black box 8 × 2.2 with `logo.jpg` as a `MeshBasicMaterial` map on its face, the texture loaded before the warm-up.
  - Glass double doors 3.6 × 5: transparent standard material at opacity .25, gold handles.
  - A balloon arch over the doors: about 60 instanced spheres in palette colours on an arc of radius 3.4.
  - A lavender carpet: a plane 3 × 10 at z 0–10.
- [ ] **Step 5: Build the ribbon.**
  - Two gold stanchions at x = ±2.6, z = 2.
  - Two ribbon halves, flat boxes 2.6 × .3 × .03, satin lavender, each pivoting at its stand.
  - A bow at the centre: two torus-knot-like loops (scaled tori) and two tails.
  - On `S.cut`, over 1.2 s, each half rotates down by 80° around its pivot and the bow drops and fades.
  - 160 confetti quads (InstancedMesh, palette colours) burst from the bow along ballistic paths for 4 s.
  - The doors slide `x ± 1.9` from `S.cut` + 0.6 s.
- [ ] **Step 6: Set the camera keys.**
  - g 0: `[0,150,120] → [0,190,-60]`, sky, the engine's opening.
  - g 1.0: street wide `[0,6,40] → [0,6,0]`.
  - g 1.6: `[0,4.5,22] → [0,5,0]`.
  - g 2.1: ribbon close `[0,3.2,9] → [0,2.6,0]`.
  - g 2.8: the same.
  - g 3.2: through the doors `[0,3.2,-2] → [0,3,-20]`.
  - Keep the engine's portrait offsets pattern (`tall`), so the shop sits below the hero text on phones.
- [ ] **Step 7: Bake and run the check.** `bake(shop, [doors, ribbon pivots])`. Run the check. Expected: all calls ≤ 140, no errors. Review the screenshots by eye.
- [ ] **Step 8: Commit** with message "3D: pastel universe, shop front, ribbon cutting, doors".

### Task 4: 3D, part 2: the boutique interior (g 3–5)

**Files:**
- Modify: the module script in `index.html`.

**Interfaces:**
- Produces:
  - `garment(kind, colour, pattern)`, which returns a `THREE.Group` (hanger included). `kind` is one of `'ruffle'`, `'smock'`, `'tee'`, `'cardi'`, `'dungaree'`, `'skirt'`. `pattern` is one of `'plain'`, `'gingham'`, `'stripe'`, `'floral'`, `'dots'`. Materials are cached per colour and pattern, so `bake` merges them into a few draw calls.
  - `room` (Group).
  - `KEYS` entries for 3.2–5.

- [ ] **Step 1: Extend the 3D check** with `?at=` 3.6, 4.2, 4.6 and 4.9. Same assertions.
- [ ] **Step 2: Run the check and see it fail.** Expected: the screenshots show an empty room, which fails review, and the calls may exceed the budget once garments are added unbaked.
- [ ] **Step 3: Write `garment()`.**
  - Each garment is an `ExtrudeGeometry` from a 2D silhouette, depth .06, bevel .02.
  - **Silhouettes:**
    - ruffle: bodice, then 3 widening tiers with scalloped hems
    - smock: A-line with puff sleeves
    - tee: tee shape
    - cardi: tee shape with a front line and 4 heart buttons (small extrusions)
    - dungaree: bib with straps and legs
    - skirt: a pleat zigzag hem
  - **Patterns.** Canvas textures, 128 px, tinted by `material.color`.
  - **Hanger.** A gold torus arc and hook. Garment size is about 1 × 1.4.
- [ ] **Step 4: Build the room.**
  - The shell: interior x −9 … 9, z −2 … −40, height 7.
  - The right wall at x = 8.6 is the niche wall:
    - a lavender front panel, a `wallGeo` with 4 hole arches 4 × 5.2, `k = .5`
    - a cream pegboard plane behind, from a painted dot texture
    - a warm LED tube along each arch's inner edge, emissive, plus bead spheres instanced along the arch
    - per niche, a top shelf with folded stacks (instanced flat boxes in palette colours) and one plush toy built from spheres (bunny: head, ears, body)
    - per niche, a gold rail with 5 garments of mixed kind, colour and pattern
  - The low bench: a lavender box 1 × 30 at the wall foot, with a drawer-line texture and two emissive "book nook" planes painted "DREAM BIG" and "LITTLE ICONS".
  - The floor: terrazzo (a canvas with cream base and coloured speckles) and a lavender arc stripe (a `RingGeometry` segment).
  - Three quilted leaf cushions (an extruded leaf shape with a quilted texture).
  - The ceiling: white, with a black track and 8 spot cans. Use 2–3 warm `PointLight`s, not real spotlights.
  - The left wall: cream, with a full-height round mirror (light grey metallic, no reflector) and two round display tables of folded sets and bucket hats (lathe).
  - The back wall: a lavender wall with the logo board.
  - The shop-front display windows from Task 3: hang a rail of 4 garments in each.
- [ ] **Step 5: Set the camera keys** for 3.2 to 5:
  - entering `[0,3.2,-4] → [6,3,-16]`
  - tour along the niche wall `[2.5,3,-10] → [8.6,3,-14]` to `[2.5,3,-30] → [8.6,3,-34]`
  - turn to the back wall at 5
  - Captions `#n1`–`#n4` line up with the niches.
- [ ] **Step 6: Bake and run the check.** `bake(room)` and the garment groups. Run the check: expected calls ≤ 140 and no errors. Check the screenshots look like the reference photo's mood.
- [ ] **Step 7: Commit** with message "3D: lavender boutique with arched niches and Korean-style kids clothes".

### Task 5: 3D, part 3: map pin, dua balloons and balloon release (g 5–10)

**Files:**
- Modify: the module script in `index.html`.

**Interfaces:**
- Consumes: `S.duas`, `S.fresh`, `S.read`, `S.wave`, `#tags` and `FRONT`.
- Produces: `S.done = true` once every balloon has risen above y = 120.

- [ ] **Step 1: Extend the checks.**
  - `?at=` 5.5, 6.5, 7.5, 8.4, 9.2 and 9.8: same assertions.
  - **Dua test on the static server (Review Focus 3 and 4):**
    - At `?at=8.3`, fill name `<img src=x onerror=alert(1)>` and dua "Barakallah", then submit.
    - Expect `#duaWa` not hidden, and `document.querySelectorAll('#tags img, #reader img').length === 0`.
  - **Dua test on `serve2.js` (static files plus the API) with seeded duas:**
    - At `?at=8.4`, 8 visible name tags.
    - Clicking a tag opens `#reader` with text.
- [ ] **Step 2: Run the checks and see them fail.** Expected: no balloons and no tags.
- [ ] **Step 3: Build the map pin.** A lavender lathe pin with a cream ring, bobbing at (0, 14, 0) above the shop, visible for g 6.5–7.6.
- [ ] **Step 4: Build the dua balloons.**
  - Copy the engine's `floatDuas` and rename `duaMesh` to `balloonMesh`.
  - The geometry is a balloon lathe with a knot, instanced, with a per-instance palette colour.
  - Strings are one `LineSegments` from the knot to `FRONT`.
  - Ring radius 3.2 around `FRONT`, heights 4–6.5, bobbing.
  - Visible for g 7.3–9.6, names for 7.75–8.95.
  - Tags use the engine's `.tag` / `.back` placement.
- [ ] **Step 5: Build the finale.**
  - 400 balloons on phones, 600 on desktop.
  - They rise in a wave from `FRONT` once `S.wave` is set: speed 1–2.4, sway, colours from the palette.
  - Stars twinkle brighter: `starMat.size` pulses.
  - `S.done` is set when all are above 120.
  - The finale camera keys: `[0,6,26] → [0,8,0]`, then tilt up to `[0,10,30] → [0,60,-40]`.
- [ ] **Step 6: Run all checks.** `node --test`, the shell checks and the 3D checks. Expected: all pass, calls ≤ 140 everywhere, and the wedding-word grep is empty.
- [ ] **Step 7: Commit** with message "3D: map pin, dua balloons with names, balloon release finale".

### Task 6: Smoothness pass and publishing

**Files:**
- Modify: `index.html` (tuning only)
- Modify: `README.md` (final Vercel steps)

- [ ] **Step 1: Measure smoothness.**
  - Run the engine's `journey.js` harness against this site: 390×844, 4× throttle, g 0 → 9.9 over 20 s.
  - Expected: median ≤ 25 ms in every half-chapter, and no frame over 100 ms after the loader.
- [ ] **Step 2: Fix what goes over budget, cheapest first.** Merge any materials that haven't been merged yet, cut instance counts on `small`, or hide groups outside their g range.
- [ ] **Step 3: Check every chapter at two sizes.** Screenshots at 390×844 and 1280×800, reviewed by eye. Also confirm that reduced motion shows all text.
- [ ] **Step 4: Commit and push.**
  - Commit with message "Smoothness pass".
  - Ask the owner for an empty GitHub repo URL. Add it as `origin` and push `main`.
  - Give them the Vercel steps: import, Storage → Upstash, `ADMIN_KEY` (newly generated), redeploy, and the owners' page URL.
