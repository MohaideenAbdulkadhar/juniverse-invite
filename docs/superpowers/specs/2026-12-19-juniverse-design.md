# Juniverse grand opening invitation: design

Date: 19 December 2026. Agreed in chat: the owner approved the plan by sending the map link and WhatsApp number.

## Intent

Juniverse is a kidswear brand selling Korean-style and trending kids' clothes. Its shop opens on **Friday, 25 December 2026**. The owners are **B. Mohamed Thanveer** and **B. Mohamed Musthaq**. They want an invitation website to share on WhatsApp with family, friends, community and customers. It should have the same 3D "wow" as the Noor Imran & Samreen Nikah invitation, which they loved, but live in the brand's world. Phones come first.

## Goals

- **Brand look.** Lavender like their shop reference photo, plus their JR crown logo (`logo.jpg`).
- **Ribbon.** Guests cut a ribbon, and the shop doors open into the boutique.
- **Quran and dua.** Surahs for a blessed opening, quoted exactly.
- **Shared duas.** Every guest sees every dua, with names. The owners get a private page to delete unwanted ones.
- **Details.** Date, time, countdown, calendar, map, WhatsApp.
- **Speed.** Smooth on mid-range phones.

## Non-goals

- RSVP (removed from the Nikah invitation at the owner's request)
- Online shop or product catalogue

## Anti-goals: what would count as a failure

- Leftover wedding wording
- Licensed characters, such as the Minion in the reference photo
- Any mistake in Quran or hadith text
- Any interaction that traps scrolling
- Shipping the reference photo itself: it is a style reference only

## Constraints

- **Deadline.** Live well before 25 Dec, so the link can be shared.
- **Stack.** Static, no build step. three.js r169 from the CDN. Hosted on Vercel.
- **Separation.** A separate folder (`Desktop/juniverse`), git repo and Vercel project from the Nikah invitation.
- **Duas storage.** Upstash Redis through `api/duas.js`, with every key prefixed `juniverse:`. Even if the same store is connected, its duas then never mix with the Nikah ones.
- **Phone performance.** Draw calls about 120 or fewer. Bake static meshes. Instance repeated things. Warm up shaders behind the loader. Adapt the pixel ratio to the device.

## Approaches

| | Approach | Trade-off |
|---|---|---|
| **A (chosen)** | Reuse the Nikah engine: scroll chapters, camera keyframes, time of day, bake, name tags, dua client and API, adaptive quality. Build a new 3D world and new content. | Already tuned for phones. Fastest route to a polished result before the deadline. |
| B | 2D illustrated scroll story | Lighter, but loses the 3D they asked for |
| C | Video invitation like the reels | Nothing interactive (ribbon, scratch, duas) and no live countdown |

## The journey

| # | Chapter | What happens |
|---|---|---|
| 0 | Bismillah | A pastel "universe": starry violet sky, a ringed lavender planet, small planets. An arched card outlined in glowing beads holds the Bismillah with translation, the logo (screen-blended on the dark sky), "Grand Opening", the date line and an "Open the invitation" button. |
| 1 | The shop | The camera descends to a lavender boutique at dusk, described under "The shop" below. Text: "Little icons. Limitless style." and "A kidswear boutique of Korean & trending designs". |
| 2 | The ribbon | A lavender satin ribbon with a big bow runs between two gold stands. A gold scissors button says "Cut the ribbon". The ribbon cuts itself if the guest scrolls past about 55%. The halves fall, confetti bursts and the glass doors slide open. Caption after the cut: *Al-Isra 17:80* (below). |
| 3 | The verses | The camera glides inside. *Hud 11:88*, then *Al-Qasas 28:24*, fade in. |
| 4 | Inside | A tour along the niche wall, described under "Inside the boutique" below. A small caption appears for each niche. |
| 5 | The hosts | Two lavender swing tags on strings, "B. Mohamed Thanveer" and "B. Mohamed Musthaq", with a salam inviting guests and their families. |
| 6 | Opening day | A small scratch-to-reveal gift tag. Tapping "Reveal" works too, and it reveals itself on scroll-past and under reduced motion. Inside: Friday · 25 December 2026 · time. Then the countdown and "Add to Google Calendar". The date is also real page text. |
| 7 | Visit us | "Juniverse Kidswear", with buttons "Open in Google Maps" (share.google link) and "WhatsApp us" (919080946789). The camera is back outside, with a lavender map pin bobbing over the shop. |
| 8 | Duas | Name and dua turn into a balloon with the guest's name, tied in front of the shop. Tap a name to read its dua. "Read all duas". Saved online through `/api/duas`, with a WhatsApp fallback. The owners' page is `duas.html#ADMIN_KEY`, with Delete. |
| 9 | Finale | "Release the balloons", which also happens on its own at 30% of the chapter. Pastel balloons rise into the starry sky. Then the host's dua (Sahih Muslim 2042) in Arabic and English, the logo, "Little icons, limitless style", "With love, B. Mohamed Thanveer & B. Mohamed Musthaq", and "Back to the start". |

**The shop:**
- rounded-arch display windows outlined in bead lights
- a striped scalloped awning
- a black signboard carrying the logo
- a pastel balloon arch over the glass doors
- a lavender carpet

**Inside the boutique, like the reference photo:**
- a lavender wall with rounded arch niches, lit by warm LED strips and bead lights, over a cream pegboard
- gold rails of Korean-style kids' clothes: tiered ruffle dresses, puff-sleeve smock dresses, gingham and striped sets, knit cardigans, dungarees, pleated skirts and bucket hats
- clothes in lavender, blush, butter, mint, baby blue and cream
- folded stacks and generic plush toys on the shelves
- a low lavender drawer bench with lit book nooks
- a terrazzo floor with a lavender arc, quilted leaf cushions, track lights and a potted plant

### Quoted texts

Verses are taken verbatim from quran.com (imlaei text, Sahih International translation). The hadith comes from the Sahih Muslim dataset.

- **Al-Isra 17:80 (part):** وَقُل رَّبِّ أَدْخِلْنِي مُدْخَلَ صِدْقٍ وَأَخْرِجْنِي مُخْرَجَ صِدْقٍ
  "And say, 'My Lord, cause me to enter a sound entrance and to exit a sound exit.'"
- **Hud 11:88 (part):** وَمَا تَوْفِيقِي إِلَّا بِاللَّهِ ۚ عَلَيْهِ تَوَكَّلْتُ وَإِلَيْهِ أُنِيبُ
  "And my success is not but through Allah. Upon Him I have relied, and to Him I return."
- **Al-Qasas 28:24 (part):** رَبِّ إِنِّي لِمَا أَنزَلْتَ إِلَيَّ مِنْ خَيْرٍ فَقِيرٌ
  "My Lord, indeed I am, for whatever good You would send down to me, in need."
- **Sahih Muslim 2042:** اللَّهُمَّ بَارِكْ لَهُمْ فِي مَا رَزَقْتَهُمْ وَاغْفِرْ لَهُمْ وَارْحَمْهُمْ
  "O Allah, bless them in what You have provided them, and forgive them and have mercy upon them."

## Look

- **Palette.** Lavender `#b98fd8` and `#9b6cc3`, night violet `#1b1340`, cream `#f7e3c6` (the logo letters), blush `#f6b9cc`, butter `#ffe08a`, mint `#bfe8d5`, baby blue `#bcd8f4`, with soft gold for the stands and scissors.
- **Fonts.** Fredoka for headings, Nunito for text, Amiri for Arabic.
- **Logo.** On the dark sky it uses `mix-blend-mode: screen`, so its black background disappears. In 3D it sits on a black signboard. The JR square can be clipped with rounded corners wherever it needs to sit on a light background.

## Calls Claude made (the owner can overrule any of them)

- Balloons instead of lanterns, to suit a kids' brand.
- The opening time is 10:00 AM to 1:00 PM (confirmed by the owners on 20 December 2026).
- The owners appear in the order the owner wrote them.
- The verses and the hadith are listed above.
- The venue name comes from the map link. The address is left empty.

## Left to the builder

Exact geometry, camera keyframes, copy polish, and how many clothes fit within the phone budget.
