# Stone Aura — visual asset sources and licences

## Owner-supplied photos and logo (received 2026-10-30)
Supplied by the client for use on the site. Cropped and exported to WebP (slides 1280/1920 + portrait 720/1080, cards 480/800). The full-size originals are not committed.

| Files | Subject | Source upload |
|---|---|---|
| `logo-emblem-{dark,light}-{160,480}`, `logo-full-{dark,light}-{720,1200}`, `favicon-64` | Stone Aura logo, background keyed out; "light" is recoloured for dark backgrounds | logo JPEG (1536×1024) |
| `hs-plant`, `hs-conveyor` | crushing/screening plant with trucks; conveyor discharge | WhatsApp photos 1280×960 |
| `hs-jally`, `m-12mm` | jally pouring onto a stockpile beside a tipper | IMG_5731 (iPhone) |
| `hs-jally20`, `m-20mm` | 20 mm jally stockpile | iPhone photo |
| `hs-msand`, `m-msand` | M-Sand falling from a conveyor | iPhone photo |
| `hs-blocks`, `m-block-6`, `m-block-8` | stacks of solid concrete blocks | iPhone photos |
| `hs-quarry`, `m-foundation` | excavator on quarried stone | WhatsApp photo 1280×960 |
| `hs-foundation`, `m-foundation` | pile of foundation-size granite stone — captioned "Foundation size stone" in the client's chat | IMG_5763 (iPhone ProRAW DNG) |
| `m-6mm` | pile of 6 mm crushed stone beside the blue plant building and conveyor, cropped square | IMG_5737 (iPhone) |
| `m-granite` | stacked 2×2 ft granite slabs (Granite Slabs card) | WhatsApp photo 719×1280 |
| `m-sand-2x` | damp washed sand stockpile; used for **both** double-wash and triple-wash cards per the client's note | screenshot 1320×854 — **confirm it is the owner's photo** |
| `stone-aura.vcf` | vCard for the "Save contact" buttons | generated |

Not yet used: crane/gantry photo (granite block handling).

**Still needed from the client** (named in their chat, not received): the "GSB wet mix" photo (grey gravel pile by a green wall). Until then the GSB card uses stock `p-gsb`.

## User-supplied illustrative photos (source and licence not confirmed)
Supplied by the client in chat as illustrative imagery. Source and licence are **unknown**: confirm both before publishing, then add a credit to the footer. They are labelled "illustrative" on the site.

| Files | Used on | Notes |
|---|---|---|
| `ill-driveway-480/800` | Cobble Stone card | paved driveway with stone slabs and grass joints (not cobble) |
| `ill-quarry-1200/2400` | About section image (after the hero), in place of the mountain quarry photo | stone quarry with trucks and a crane; source image is 739×415, so both sizes are upscales |
| `m-40mm-480/800` | 40 mm jally card | grey angular crushed-stone pile, cropped square; client-supplied picture captioned "40 mm" in chat (source image ~500 px, so the 800 px file is an upscale) |

`app-residential-900` (Residential construction) and `app-paving-900` (Paving & parking) and `app-commercial-900` (Commercial projects, 534 px source, upscaled) are client-supplied photos in chat, with source and licence unconfirmed; the paving one is an upscale of a 414 px image.

Not used yet: one construction photo (concrete block wall) that was supplied with them.

## Stock
All other photography on the site is **illustrative stock**, not Stone Aura's own quarry, plant, machinery, staff or projects. The site labels it that way in the hero ("Illustrative footage"), on the About image, in the materials and process notes, and in the footer credits.

- **Pexels licence** (https://www.pexels.com/license/): free for commercial use, no attribution required, modification allowed.
- **Unsplash licence** (https://unsplash.com/license): free for commercial use, no attribution required. Selling the photos unaltered or building a competing service isn't allowed.

Credits are listed anyway, in the footer and below. Everything was downloaded on 2026-10-26.

## Former hero film (`assets/video/`, posters `assets/images/hero-poster*`) — no longer used on the page
| Source | Use | Master |
|---|---|---|
| Pexels video 17094405 — https://www.pexels.com/video/17094405/ | Shot 1: conveyor reveal over stockpiles at sunset (0–7.5 s); poster frame | 3840×2160, 29.97 fps |
| Pexels video 17094323 — https://www.pexels.com/video/17094323/ | Shot 2: drone push-in over stockpiles and processing plant at dusk (3–15 s); stills for the process "Washing" and "Supply" stages | 3840×2160, 29.97 fps |

Delivered versions: 2560×1440 for screens ≥1700 px wide, 1920×1080 otherwise, and a native 720×1280 portrait cut for phones. Each comes as VP9 WebM (preferred) and H.264 MP4 (fallback), silent, 18.3 s. To rebuild them, run `_work/stock/build_video.sh`.

## Photography (Unsplash, `assets/images/`)
The `p-12mm`, `p-20mm`, `p-gsb`, `p-msand`, `p-sand-2x`, `p-foundation`, `p-cobble`, `p-granite`, `p-block-6` and `p-block-8` files are no longer used (replaced by owner photos); `a-masonry` still uses the block-wall photo.

| File prefix | Subject | Unsplash page | Photographer |
|---|---|---|---|
| p-6mm | grey/blue fine stone chips | https://unsplash.com/photos/grey-and-blue-pebbles-McMw8DdSlJ4 | @mitchellf0x |
| p-12mm | grey crushed chips | https://unsplash.com/photos/black-and-white-abstract-painting-_OUi6HxZ8aY | @nadinmario |
| p-20mm | angular crushed stone | https://unsplash.com/photos/a-pile-of-rocks-sitting-next-to-each-other-kcRGnpAmo-s | @nicgeo99 |
| p-40mm | large angular stone | https://unsplash.com/photos/photo-of-gray-rocks-WkpRaJG5CQY | @itsnathan001 |
| p-gsb | stone + fines mix | https://unsplash.com/photos/a-black-and-white-photo-of-rocks-and-gravel-s7uIDh2sBcg | @pretzelman |
| p-msand | fine crushed-stone sand | https://unsplash.com/photos/gray-and-black-stone-fragments-P_GVmDmka6s | @thejmoore |
| p-sand-2x | sand stockpile + conveyors | https://unsplash.com/photos/large-sand-and-gravel-piles-with-industrial-conveyors-HkxPrTZGEl8 | @omikron |
| p-sand-3x | sand plant + stockpile | https://unsplash.com/photos/sand-processing-machinery-and-large-pile-of-sand-Ju8a_9Tt7-k | @omikron |
| p-foundation | large rough stone | https://unsplash.com/photos/a-pile-of-rough-gray-rocks-1u0_8_shypg | @margot97 |
| p-cobble | granite setts | https://unsplash.com/photos/brown-and-gray-bricks-kcyI_GZsXTw | @jimtography |
| p-granite | speckled grey granite | https://unsplash.com/photos/a-close-up-of-a-grey-surface-oVdcLa0GEU8 | @enginakyurt |
| p-block-8 | stacked concrete blocks | https://unsplash.com/photos/stacks-of-concrete-paving-stones-on-a-wet-surface-otareJQsBMs | @skstrannik |
| p-block-6, a-masonry | concrete block wall | https://unsplash.com/photos/grey-brick-wall-during-daytime-NHkIzoZwxe0 | @timmossholder |
| proc-quarry | benched quarry face | https://unsplash.com/photos/a-large-rock-wall-u6zVikMNTmQ | @jetztabertempo |
| proc-primary | crushing plant | https://unsplash.com/photos/brown-and-white-wooden-building-w5Lp7kATuvo | @rstar50 |
| proc-secondary | crushing & screening line | https://unsplash.com/photos/construction-site-during-daytime-FDfdZg_JIdI | @josiahfarrow |
| proc-screen | plant tower and conveyors | https://unsplash.com/photos/a-large-cement-plant-sitting-on-top-of-a-dirt-hill-tJPSKUrkOxQ | @artistseyes |
| proc-classify | screen and sand pile | https://unsplash.com/photos/a-large-pile-of-sand-next-to-a-metal-structure-lCAhI5WA8LM | @dypeskogen |
| about-quarry | mountain quarry at dusk | https://unsplash.com/photos/a-rocky-mountain-range-Ts4XNhBd7QY | @ingsamu |
| a-roads | road roller on base course | https://unsplash.com/photos/yellow-and-black-heavy-equipment-on-snow-covered-ground-during-daytime-XeRqsvi9qBc | @luandmario |
| a-residential | modern house | https://unsplash.com/photos/white-and-brown-concrete-building-under-blue-sky-during-daytime-_TPTXZd9mOo | @webaliser |
| a-commercial | high-rise with cranes | https://unsplash.com/photos/low-angle-photography-of-cranes-on-top-of-building-8Gg2Ne_uTcM | @danist07 |
| a-concrete | rebar for a slab | https://unsplash.com/photos/two-men-working-sgYamIzhAhg | @etiennegirardet |
| a-paving | granite-paved street | https://unsplash.com/photos/high-rise-buildings-under-cloudy-sky-9aYAaVjm3_o | @zacharyshakked |

Sources were downloaded at 2400 px wide (`_work/stock/photos/`, not committed). `_work/stock/build_images.py` exports the responsive WebP sets (products 480/800 px, process 960/1600 px, applications 900/1600 px).

## Fonts (`assets/fonts/`)
Instrument Serif, Manrope and Space Grotesk, all under the SIL Open Font License 1.1. They're self-hosted latin subsets taken from Google Fonts.

## Removed from the site
- The previous AI-generated set (330–650 px product thumbnails and others) and the earlier Higgsfield portrait hero. Both are kept locally in `_work/retired-assets-img/` but no longer used.
- The owner-uploaded screenshots (Google Lens overlays and unclear rights). They're kept locally in `_work/uploads/`.


## Update 2026-12-11
Cards `m-20mm`, `m-12mm`, `p-gsb` (GSB wet mix), `m-40mm` and `ill-driveway` (cobble stone) were replaced with five new client-supplied photos (square crops, 480/800 WebP). Source and licence of the 45 mm close-up and cobble photos are unconfirmed.

`a-concrete` (Concrete & foundations tile) replaced 2026-12-11 with Pexels photo 19408681, "Men Building a Foundation" by Mehmet Turgut Kirkgoz — https://www.pexels.com/photo/men-building-a-foundation-19408681/ (Pexels licence). Illustrative stock, not Stone Aura's own site.

`a-roads` (Roads & infrastructure tile) replaced 2026-12-11 with Pexels photo 8809464, "Yellow Heavy Equipment Grading a Dirt Road" (Construccion Total) — https://www.pexels.com/photo/yellow-heavy-equipment-grading-a-dirt-road-8809464/ (Pexels licence). The Walls & masonry tile (`a-masonry`) was removed from the Applications grid.

`a-roads` re-replaced 2026-12-11 with the client-supplied grader-on-gravel-road photo (808×1010 source, cropped 4:5, upscaled and lightly sharpened; replaces the Pexels photo noted above).
