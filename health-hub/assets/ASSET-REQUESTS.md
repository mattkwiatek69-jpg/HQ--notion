# Primal Health Hub: artwork still to create

Nothing is required: every food, product, Library group and section has a picture. Field Guide set 2 below was delivered and is in place (Nov 2026).

## Worth redoing if you want them sharper

The 62 pictures from the numbered grid were about 110 pixels each in the source image. They look right at the sizes the hub uses (52 to 84 pixels) but are soft on a large high-density screen. The four section pictures are shown largest, so they benefit most. To redo any of them, generate it on its own and send the PNG with the same file name:

| File | Object |
|---|---|
| `band-plan.png` | a worn leather-bound planner with a ribbon marker |
| `band-today.png` | a low sun rising over a single smooth stone |
| `band-library.png` | a small stack of three cloth-bound field guides |
| `band-products.png` | a woven basket holding a glass jar and a wooden brush |

> Create one editorial illustration of [OBJECT] for a Raw Primal health field guide. Match the attached approved reference's painterly natural-history style, warm soft lighting, scale, perspective, and detail. Restrained olive/moss/ochre/terracotta and natural neutrals. One recognizable isolated object, around 70% of a square canvas, generous margins, transparent background, clean silhouette readable at 64px. No text, frame, badge, scenery, or dramatic shadow. High-resolution transparent PNG.

## When you add something new

A new food or product you add inside the hub shows the bowl symbol or no picture. Send a picture for it the same way and it gets wired in with one line.

## Field Guide set 2 (delivered and in place, Nov 2026)

All 38 files matched a slot. Optimised copies are in `assets/field/` (and `assets/illus/band-*.webp` for the four section pictures) and listed in `assets/manifest.json` with `"set": 2`. The prompts below are kept for reference if a picture is ever redone.

The supplied Field Guide pack (specimens and banners) now carries the Library, Week and Guide. Some parts of the hub still use the older mixed icon packs, so they look less finished beside it. This set would make every section speak one visual language. None of it is required: the hub works without it, and each item has a slot and a fallback already.

### Master prompt for every specimen (square, transparent)

> Create one natural-history specimen illustration of [OBJECT] for the "Primal Field Guide", matching the attached reference specimens (dried wheat, branching cedar root, banded river stone, amber-veined flint, cedar twig, ammonite). Painterly, realistic, softly lit from the upper left, warm neutral palette with olive, moss, ochre and terracotta accents. One object, isolated, about 70% of a square canvas, generous margins, transparent background, crisp silhouette that still reads at 32px. No text, labels, frame, ground shadow, scenery or props. 1024 × 1024 transparent PNG.

Attach `assets/field/` specimens (any two) as the style reference every time.

### Routine kinds (10) → Routines group headings and filter chips (replaces the mixed-style kind icons)

| File | Object |
|---|---|
| `kind-fascia.png` | a worn cork massage ball resting against a fern frond |
| `kind-myo.png` | a carved wooden spoon with a sprig of fresh mint |
| `kind-face.png` | a pale jade gua sha stone on a sage leaf |
| `kind-tape.png` | a roll of tan cotton kinesiology tape, end slightly lifted |
| `kind-breath.png` | a dandelion seed head with three seeds drifting free |
| `kind-lymph.png` | one clear water droplet resting on a lady's-mantle leaf |
| `kind-sprint.png` | a pair of worn leather barefoot shoes, laces loose |
| `kind-gym.png` | a cast-iron kettlebell with two oak leaves at its base |
| `kind-posture.png` | a straight beech twig balanced upright on a flat stone |
| `kind-nervous.png` | a single curled fiddlehead fern |

### Product groups (8) → Products group headings (replaces the current mixed set)

| File | Object |
|---|---|
| `pg-tape.png` | a linen pouch with tape rolls and a small mouthpiece |
| `pg-tools.png` | a fascia ball, a wooden foam roller and a marble on linen |
| `pg-posture.png` | a slant board of raw oak, side view |
| `pg-skin.png` | an amber glass dropper bottle beside a beeswax block |
| `pg-oral.png` | a neem twig toothbrush and a small clay pot of tooth powder |
| `pg-home.png` | a glass water carafe with a sprig of rosemary |
| `pg-food.png` | a honeycomb section on a wooden board |
| `pg-groom.png` | a boar-bristle brush and a wide-tooth wooden comb |

### Nutrition shortcuts (6) → the six Nutrition buttons in the Library and on Nutrition

| File | Object |
|---|---|
| `nut-approved.png` | a stoneware bowl of eggs, berries and a piece of raw cheese |
| `nut-avoid.png` | a dented, unlabelled tin can lying on its side |
| `nut-plate.png` | a stoneware plate with seared steak, a soft egg and ripe fruit |
| `nut-timing.png` | a brass kitchen timer |
| `nut-recipes.png` | a folded recipe card under a sprig of thyme (no legible writing) |
| `nut-map.png` | a stone mortar and pestle with pumpkin seeds |

### Nutrition shortcuts, wanted (Nov 2026): Snacks, Cheese ranking, Terms

These three tabs use stand-in pictures until these exist (`fig`, `cheese`, the research magnifier). Same style and prompt frame as the six above; save as `field/nut-snacks.webp`, `field/nut-cheese.webp`, `field/nut-terms.webp` and change `NTIC` in `index.html`.

| File | Object |
|---|---|
| `nut-snacks.png` | a halved fig and a small wedge of raw cheese on a slate, a drizzle of honey |
| `nut-cheese.png` | a wheel of hard aged cheese with one wedge cut, on a wooden board |
| `nut-terms.png` | a small leather-bound field notebook, closed, with a pencil (no legible writing) |

### Empty and finished states (5)

| File | Object | Where |
|---|---|---|
| `state-day-done.png` | a small cairn of three stones in low evening light (still transparent) | Day, when every item is logged |
| `state-inbox-empty.png` | an open field notebook with one pressed leaf | Library Inbox, nothing waiting |
| `state-no-results.png` | a brass magnifying glass over a single leaf | Find and filters with no match |
| `state-empty-slot.png` | an empty woven basket | a part of the day with nothing planned |
| `state-saved-empty.png` | a closed cloth-bound field guide with a ribbon marker | Saved, nothing saved yet |

### Wide banners (3:1, 2880 × 960, no transparency)

> Create a wide editorial banner for the "Primal Field Guide" matching the attached Field Guide banners (spruce at dusk, cedar and fern). Painterly natural-history still life or landscape, soft directional light, restrained olive, spruce, ochre and warm neutral palette. Keep the left 40% calm and nearly empty (title text sits there); put the subject on the right. No text, logos, people or frames. 2880 × 960.

| File | Subject | Where |
|---|---|---|
| `routines-banner.png` | morning mist over long grass with a low sun | Routines header |
| `products-banner.png` | a weathered oak workbench with jars, a brush and a fascia ball | Products header |
| `cedar-canopy-dark.png` | the cedar slice and fern on a deep spruce-green ground | Library header in dark mode |
| `fern-plate-dark.png` | the pressed fern on a deep spruce-green ground | Guide header in dark mode |

### App icon

| File | Brief |
|---|---|
| `app-icon.png` | 1024 × 1024, a single spruce silhouette with a small ochre sun behind it on spruce green `#273A2C`, flat painterly, centred, no text, readable at 32px |

Send the PNGs with these names and each is wired in with one line.

## Field Guide set 3 (delivered and in place, Nov 2026)

The almanac overhaul (week at a glance, planner Day, editorial topic pages, phone strips) works with what is in place now. These pictures would take it further. Each has a slot planned; none is required. Generate them in ChatGPT (or any image tool), attach two files from `assets/field/` as the style reference every time, and send the PNGs back as they are: they will be optimised, matched to their slot and listed in `assets/manifest.json`.

### 1. Topic chapter plates (6) → the header of every topic page on wide screens

The topic pages now read like a printed field guide, but their header is a plain specimen on paper. A wide plate per chapter, with the title on the clear left, would give every topic the presence the section banners have.

> Create a wide natural-history plate for the "Primal Field Guide" chapter "[CHAPTER]", matching the attached reference banners (spruce at dusk, cedar canopy, pressed fern). Painterly and realistic, warm paper-toned background (#F6F3E8) fading to clear on the left; the subject sits only in the right third: [SUBJECT]. Soft daylight from the upper left, olive, moss, ochre and terracotta accents, calm and uncluttered. The left 55% must be empty paper so a large serif title can sit on it. No text, people, logos or frames. 2880 × 960 PNG. Then make a second version on a deep spruce background (#1F2C22 to #273A2C) for dark mode, same composition.

| File (light / dark) | Chapter | Subject |
|---|---|---|
| `plate-nutrition.png` / `plate-nutrition-dark.png` | Nutrition | a sheaf of ripe wheat and a wooden bowl of raw honey on a linen cloth |
| `plate-move.png` / `plate-move-dark.png` | Movement & posture | an exposed cedar root system gripping a mossy stone |
| `plate-sleep.png` / `plate-sleep-dark.png` | Sleep & recovery | smooth river stones in shallow water at dusk, one sprig of lavender |
| `plate-energy.png` / `plate-energy-dark.png` | Energy & hormones | a split flint nodule with amber veins lit by low morning sun (no food) |
| `plate-env.png` / `plate-env-dark.png` | Environment & personal care | a cedar twig, a folded linen towel and a clear glass of water on a stone ledge |
| `plate-ref.png` / `plate-ref-dark.png` | Reference | an ammonite fossil resting on an open, blank field notebook |

### 2. Parts of the day (4) → the Day timeline headings (Wake, Morning, Training, Evening, Bed)

The Day headings still use pictures from the older mixed packs. Four specimens in the set 1 and 2 style would make the Day read like one page of the almanac.

> Create one natural-history specimen illustration of [OBJECT] for the "Primal Field Guide", matching the attached reference specimens. Painterly, realistic, softly lit from the upper left, warm neutral palette with olive, moss, ochre and terracotta accents. One object, isolated, about 70% of a square canvas, transparent background, crisp silhouette that still reads at 32px. No text, frame, ground shadow or scenery. 1024 × 1024 transparent PNG.

| File | Part of the day | Object |
|---|---|---|
| `day-dawn.png` | Wake and morning | a grass seed head beaded with dew |
| `day-train.png` | Training | a worn leather jump rope coiled beside a river stone |
| `day-dusk.png` | Evening | a lit beeswax candle stub in a small clay holder |
| `day-night.png` | Bed | a folded linen pillowcase with a sprig of dried lavender |

### 3. Paper grain (2) → the page background, for a printed feel

> Create a seamless, tileable texture of fine uncoated cotton paper for a printed field guide: very subtle fibres and grain, no stains, no folds, no vignette, evenly lit. Base colour #F6F3E8, variation no more than ±3% lightness so text on it stays crisp. 1024 × 1024 PNG that tiles invisibly on all four edges. Then the same texture on #171C17 for dark mode, even subtler.

Files: `paper-grain.png`, `paper-grain-dark.png`. Slot: the body background at about 8% opacity, off under the high-contrast setting.

### 4. Phone strips (5) → the 100px strip behind each section title on phones

The phone strips crop the wide banners, so on a narrow screen some subjects are cut. Purpose-made strips would keep each subject whole.

> Recompose the attached "[SECTION]" banner as a short strip for a phone: same painting style, palette and subject, but the subject fits entirely inside the right 40% of the frame and the left 60% fades to plain paper (#F6F3E8) [or deep spruce #1F2C22 for the Week strip]. No text. 1170 × 300 PNG.

| File | From |
|---|---|
| `strip-week.png` | `assets/field/spruce-dusk-1440.webp` |
| `strip-routines.png` | `assets/field/routines-banner-1440.webp` |
| `strip-library.png` | `assets/field/cedar-canopy-1440.webp` |
| `strip-products.png` | `assets/field/products-banner-1440.webp` |
| `strip-guide.png` | `assets/field/fern-plate-960.webp` |

## Earth and ember banner (delivered as ember-dusk, Nov 2026)

The Week banner (`assets/field/spruce-dusk-1440.webp`) is now the largest green area on the main page. One warmer plate would finish the Earth and ember palette. It would replace that file at the same size, with the title kept on the clear left.

> Create a wide natural-history plate for the "Primal Field Guide" Week page, matching the attached reference banners in painting style. A low ember sun setting over a dry grass plain with a few dark bare trees and a thin line of distant hills; burnt orange (#A8441B), bark brown (#2A1F18), bone (#F6F1E7) and a little dusty moss, no bright green. The left 55% must be calm, dark bark-brown sky so a large cream serif title can sit on it; the sun and trees sit in the right third. Painterly, realistic, quiet. No text, people, animals, logos or frames. 2880 × 960 PNG, and a second version 1536 × 512.

Files: `ember-dusk.png`, `ember-dusk-small.png`. Slot: `.view-head.band-week` (desktop banner and the phone strip).
