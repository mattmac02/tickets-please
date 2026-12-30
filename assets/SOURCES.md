# Asset sources

All artwork in BUILD R19 is authored in code as canvas pixel art for this game,
including the sleeper, dining and observation cars from R2, the passenger
portraits and story bubbles from R3, the signal gantry, stores crane, ice and
storm details from R4, in R5 the three night skies (first snow, harvest
moon, spring rain) and the dawn ending over the terminus, and in R6 the
engine tiers (polished boiler bands, bigger tender, bearing boxes), the per
car fittings (patchwork quilts, linen and silver, the good telescope, the
brass samovar), their brass plates, and the contract cargo and wedding
guests, in R7 the pause card, caption plate, signal shape glyphs
and curve warning plate, in R8 the snow peaks, hillside town,
Mothwater bridge, station silhouettes, interior dressing and
passenger idle animation, in R9 the second night passengers
(Bess, Casper, Delia, Alder, Emrys and the town event guests), town
event bunting, banners and themed station props, the noticeboard
poster and the conductor growth plate in the cab, and in R10 the
Valley Grand Tour dressing (the same bunting, banner and themed
props at every town in one night, banner renamed), the grand tour
journal box, the dawn ceremony card and the first night hint tag,
and in R11 the timetable mode buttons on the ticket, the pinned
per car comfort notes, the Night Mail sacks and label in the tea car,
the front squall card and the ledger Guide page, and in R12 the four
lineside vignettes (farmhouse, deer, bridge children, signal box) and
the passenger cross-talk bubbles, and in R13 the conductor profile
cards, the valley calendar stamp page, the photo moment caption
plate and the summer dark sky, in R14 the night seed and save
code box in the journal, and in R15 the title footer row and the
face traits for all 24 passengers (buns, braids, curls, glasses,
freckles, earrings, beards and moustaches), all in the existing
paper, brass and timetable materials. R15 adds no third party
artwork and no audio files; the seasonal music box motifs are
original synthesis written for this game, no copyrighted melody.
R16 adds no artwork and no audio at all: it darkens two text
colours for contrast, adds accessibility semantics, and finalises
documentation. R17 adds no artwork and no audio either: key
remapping rows in the existing paper and brass materials, gamepad
support, and an offline package. R18 adds authored pixel art in the
same hand: five stationmaster figures with name plates, lamps and
dialogue portraits, wardrobe coat and cap colours on the conductor
in the cutaway and portrait, swatch cards, and the recap and print
summary in paper and brass. R19 adds authored pixel art in the same
hand: town perk second lines on stationmaster plates, the train
name plate on the engine, and livery stripes along every car, plus
the weekly challenge box in paper and brass. No new audio. The
recorded beds below are the complete audio provenance for R19,
unchanged since R5. The favicon is an inline
data URI drawing of the train; the page makes no external requests. No third party images, sprites or fonts are
used. R8 to R19 add no new audio files; the R5 recordings below carry on
unchanged, rebalanced in R9 under a ducking bus and compressor.

## Recorded audio, BUILD R5

R5 adopts recorded public domain and CC0 beds from Wikimedia Commons, verified
per file on its Commons page on 2026-12-29, trimmed, gently compressed,
loop crossfaded where looped, and encoded as mono Ogg Vorbis. They ship in
`assets/audio-data.js` (about 1.06 MB with base64, about 0.79 MB of audio),
lazy loaded after the first click so the title stays fast, and loaded as a
script rather than fetched so the game still works from `file://`. If the
recordings cannot load, the layered WebAudio synthesis from earlier rounds
carries the night alone. Synthesis still provides the cues that must follow
the game: rail clacks, ticket punch, coin, station bell, music box, Starfall
chimes, aurora hum, kettle and carriage murmur by car.

| In game | Recording | Author | Licence | Source page | Use |
|---|---|---|---|---|---|
| crickets | Country night noise | hc | Public domain (pdsounds.org) | https://commons.wikimedia.org/wiki/File:Country_night_noise.ogg | Bramblewick and clear night bed, 8s to 30s |
| rain | Rain | ジダネ | Public domain | https://commons.wikimedia.org/wiki/File:Rain.ogg | rain and spring rain bed, 1.2s to 9.2s |
| stormRain | Rain and thunder | ezwa | Public domain (pdsounds.org) | https://commons.wikimedia.org/wiki/File:Rain_and_thunder_(1).ogg | storm bed, steady rain section 18s to 46s |
| foghorn | Fog signal Bremerhaven | Tvabutzku1234 | CC0 1.0 | https://commons.wikimedia.org/wiki/File:Fog_signal_Bremerhaven.ogg | Fogmere distant foghorn, one signal 19.3s to 26.8s, lowpassed |
| hearth | Bones breaking, wood, fire, ice crackling | stephan | Public domain (pdsounds.org) | https://commons.wikimedia.org/wiki/File:Bones_breaking_wood_fire_ice_crackling.ogg | Hearthcombe hearth crackle, 56s to 70s, lowpassed and quiet |
| teaPour | Boiling water being poured into a mug for tea | cori | Public domain (pdsounds.org) | https://commons.wikimedia.org/wiki/File:Boiling_water_being_poured_into_a_mug_for_tea.ogg | tea pour cue, trimmed to a cup |
| bells | Church bells (Leverkusen) | Natalie | Public domain (pdsounds.org) | https://commons.wikimedia.org/wiki/File:Churchbells.ogg | dawn distant bells, 26s to 36s, lowpassed |
| wind | Howling wind | Tvabutzku1234 | CC0 1.0 | https://commons.wikimedia.org/wiki/File:Howling_wind.ogg | Starfall and pass wind, calm section 9s to 12.8s, lowpassed |
| trainBed | Desiro train departing | Bert76 | CC0 1.0 | https://commons.wikimedia.org/wiki/File:DesiroTrainDeparting.ogg | running bed under synthesis clacks, 8s to 20s, heavily lowpassed so only rumble and rail rhythm remain |
| dawnBirds | Gentle breeze and birds singing | ezwa | Public domain (pdsounds.org) | https://commons.wikimedia.org/wiki/File:Gentle_breeze_and_birds_singing.ogg | dawn ending bed, 2s to 20s |

Checked and not adopted: the Work With Sounds steam locomotive recordings on
Commons (for example WWS Steamlocomotive) are CC BY, outside this round's
CC0 and public domain rule; Freesound originals need an account download, so
Commons mirrors with clear per file licences were used instead. No
copyrighted music is used; the music box motifs, one per season in R15, are
original synthesis written for this game.
