# Tickets, Please - Build Brief

Name chosen by Matt Dec 29, 2026 (working title was Night Train Conductor).
Agreed Dec 29, 2026. Matt directed: use all skills, context, and notes gathered from the other games (Dead Frequency, Melt Antarctica, Rainworks, Headwaters).

## Hard rules for this game
- Fully and exclusively 2D. Side view only. No top-down. No 3D. Very important (Matt, Dec 29, reaffirmed twice).
- This overrides the usual defaults: no Blender assets, no Three.js/Babylon.js 3D scene, no PBR/GLB pipeline for this game.
- Pixel art, Tiny Tower-esque cutaway train interior (see every passenger and car at once), with Stardew Valley-esque warmth (Matt's read on the mockups). Open choice: lean Stardew cozy, or flatter/cleaner Tiny Tower.
- No Terraria copy. Original game.
- No emojis in game or UI. No em dashes in anything.
- Keep the core as pitched, no scope creep (Headwaters lesson).

## Core loop
- Conductor on a side-view night train crossing a valley: mountains, forests, small towns, parallax layers.
- Passengers board at stops, each with a destination and a little story.
- Manage fuel, speed, timing: too fast is dangerous on curves, too slow misses connections.
- Weather rolls in: snow, fog, storms. Slow down or push through.
- Between stops walk the cars, talk to passengers, serve tea, fix small problems.
- Earn per trip, upgrade engine, add cars: sleeper, dining, observation dome.
- Route grows longer as stations unlock.
- Atmosphere is the game: warm lit windows, rain on glass, distant town lights, quiet music. Rainworks calm, but moving.

## Lessons carried over, adapted to 2D
- Atmosphere and sound first (Rainworks, Dead Frequency): real recorded CC0 sound where possible (train rhythm, rain, station ambience, tea service, bells), never cheap synthetic loops. Verify audibility on the exact deployed build after the start click, toggle both ways.
- No cheap placeholder look (all games): no homemade shapes/blobs translated to 2D means no flat rectangle sprites or generic clip-art. Authored pixel assets with consistent palette, silhouette, and detail. Sourced assets only if free, licence verified, provenance manifest kept (assets/SOURCES.md pattern), and only where they beat authored art in screenshots.
- Lighting in 2D terms: warm interior glow against indigo night, window light spill, weather overlays, parallax depth. Readability at thumbnail size.
- Decisions over chores (Rainworks/Melt): idle feel gets fixed with choices (speed vs safety, schedule vs comfort, route and upgrade trade-offs), not click mini-interactions. Do not add active mini-interactions Matt has not asked for.
- Upgrades must show immediately (Rainworks R4, Melt): buying a car or engine upgrade visibly appears, labelled, in the cutaway at once. Never invisible or unlabelled.
- Small numbered rounds, TLDR Building / Built / Next, proof pictures unasked, local vs pushed with build stamp and link/SHA, verified vs unverified stated plainly. Never call it excellent or fully verified while gaps stand.
- Concept approval is approval to build, not to ship. Style rounds ship only after built in-scene screenshots at target viewport are judged, and on Matt's word.
- Regression-check the previously working core loop after any visual round. Change only what Matt names, keep locked elements locked.
- Performance is a hard requirement: baseline frame rate and click-to-playable time, worst spikes on the busiest route (station arrival, weather, full train), loading indication from start click until first presented playable frame. Matt's laptop verdict governs over headless metrics.

## HUD and UI (excellent_game_ui_design, adapted)
- Interface belongs to the world: ticket stubs, brass fittings, timetable paper, conductor's punch. One signature motif repeated in edges, transitions, markers.
- Freestyle type with theatre for station reveals, tabular numbers for speed, fuel, time, money. No generic sans everywhere, no letterspaced micro-label template, no flat uniform panels, no emoji icons. Authored filled icon set, one hand.
- Most of the playfield stays clear: the cutaway train is the HUD. Colour means something: warm amber for comfort/reward, red only for danger (curve speed, low fuel, missed stop).
- Contextual prompts at the passenger or lever they belong to, exact input glyph, verb plus object.
- Transient surfaces count: passenger dialogue, request popups, arrival/departure boards, upgrade menu. Screenshot them, not just spawn.
- Motion and sound language matches materials: paper, brass clicks, bell, soft chime. Nothing slides like a web page.
- Vibe-code audit before shipping any UI round.

## Verification (browser_game_playtest_verification, adapted)
- Play from start with real input through the full claimed loop: depart, manage speed, arrive, board passengers, walk cars, serve/fix, earn, upgrade, save and reload. Menu, loading bar, or running audio never proves playability.
- Screenshot HUD on and off at target viewport in each phase: valley run, station stop, interior, weather, night. Inspect every detail before calling a round done.
- Solidity in 2D: conductor collision with car ends, doors, furniture; traverse every car; no walking through walls or falling out of the train; interiors fully textured, no white placeholder surfaces.
- Hunt softlocks: missed-stop states, empty fuel, full cars, save restoring a trapped state.
- Prove sound, upgrade display (before/after screenshots), and performance on the deployed build, not only local.
- Report bugs found by own play and fixed, with proof, before asking Matt to look.

## Mockups on record (Dec 29, 2026)
- Valley run: workspace/imagine_media/media-generation-actual-2d-pixel-art-game-scree-0-74ea68a1-df4d-40a1-a9bf-12ba8ec3a262.webp
- Cutaway interior: workspace/imagine_media/media-generation-actual-2d-pixel-art-game-scree-0-dd585dd7-09cc-414e-8ecb-2c4d8c9a851e.webp
- Station stop: workspace/imagine_media/media-generation-actual-2d-pixel-art-game-scree-0-003c6fb2-e3df-40bc-9710-2f0575c36058.webp
- Earlier directions (superseded by pixel steer): Storybook Snow, Moody Coast, Vintage Poster, Watercolor Valley.

## Open decisions
- Art lean: Stardew cozy pixel vs flatter Tiny Tower clean.
- Build R1 approval not yet given.

## Update Dec 29, 2026 4:36pm Toronto
- Matt: skip mobile/touch entirely, desktop is the platform. R7 is desktop accessibility, performance hardening, polish, bug hunt, then weakest verified area. Report per round, do not hold milestones.

## Status, BUILD R26

The brief above is the original Dec 29, 2026 agreement, kept as
written. Where the game stands now:

- Built and verified locally through R25: the full core loop
  (depart, drive against curve signs and the chosen timetable,
  board, walk the cutaway, punch, pour, serve, dim, decide, earn,
  upgrade with labelled cars and fittings, dawn ledger, save and
  reload), five stations, three timetables, weather front and
  squall, comfort notes, contracts, town events, the Valley Grand
  Tour, conductor growth, the second line, three conductor
  profiles, the twelve night calendar, photo moments, night seed
  and save codes, seasonal music box motifs, and resilience for
  blocked audio, storage and WebAudio.
- R26 one readable ticket: the veteran timetable ticket hierarchy
  rebuilt. Station, clock and next due big, one forecast line with
  hazard, stores and red warnings, route strip, and the weather
  front, perk, night mail, contract, tonight event and boarding
  list folded into the full ticket behind I at reading size, same
  words, nothing deleted. Minimum ticket type 12px at 1280x720
  standard; the R25 largest text forecast cap is removed, full
  largest size at 1280x720, part way step still above standard at
  1024x640 so the sign stays clear, tradeoff stated in README and
  CHANGELOG. All stations, driving legs and dawn audited, before
  and after pairs in screenshots/r26. Night one quiet HUD, title
  and prompts untouched. French expansion not merged; the shipped
  partial French is audited honestly in docs/LOCALISATION.md.
  Save codes stay TP14, R1 to R25 saves load unchanged.
- R25 one sign per station: station scene sign declutter at all
  five stations, night one and veteran. One readable station name
  sign clear of bunting, lanterns and props; the red event banner
  merged into one platform notice board (word of mouth over tonight
  event, deferred on night one until the first arrival); duplicate
  engine roofline name plate merged into the car plates so the
  stationmaster plate stands alone; arrival toast in the sky gap
  between timetable and purse; largest text forecast holds standard
  size so the timetable ends above the sign at 1280x720 and
  1024x640, before and after pairs in screenshots/r25. Title and
  first minute prompts untouched, no function deleted. Save codes
  stay TP14, R1 to R24 saves load unchanged.
- R24 first minute clarity: title untouched. The first night hint
  tag, previously unstyled behind the timetable, is now one punched
  ticket prompt at a time (walk, punch, optional tea, depart,
  throttle, brake, named and directional); the contextual prompt
  waits behind it except for warnings; forecast, route strip, word
  of mouth, controls wall and gauges wait until driving or the
  first arrival; contract and town event cards defer on night one
  (C and G still open them) and return from night two. Full night
  regression fresh Cozy to dawn plus Continue reload closes the R23
  unverified full night. Trailer audio verified in docs/TRAILER.md,
  French expansion parked. Save codes stay TP14, R1 to R23 saves
  load unchanged.
- R23 one quiet title screen: Matt called the deployed R22
  starting screen incredibly confusing and overwhelming, so this
  round is the title fix only on the R22 base. First screen shows
  title, one vibe line, the breathing train, Begin or Continue,
  and two quiet links (Ledger and cars, How to play). Timetable
  choice, tonight route, season, event and seed moved to the top
  of How to play; conductor slots stay in the journal behind a
  Conductors link there; saved summary in the ledger. Existing
  saves keep their mode. A cancelled partial R23 (French tranche,
  trailer audio, fuzz) is parked, not in this build. Docs, dist
  and zip rebuilt for R23. Save codes stay TP14, R1 to R22 saves
  load unchanged.
- R22 trailer, language and final polish: a 30 second in-game
  trailer capture script with frames, contact sheet and shot list
  in docs/TRAILER.md, no external assets and no upload; core chrome
  strings extracted to one keyed table, English identical to R21,
  with a partial French core labelled partial at the toggle, audit
  counts in docs/LOCALISATION.md; a sixth station designed on paper
  only in docs/SIXTH-STATION.md, not built, for Matt decision; the
  dawn house recomposed whole inside the frame and capsules
  crop-checked. Docs, dist and zip rebuilt for R22. Save codes stay
  TP14, R1 to R21 saves load unchanged, gaining English.
- R21 second year and conductor house: from valley year two (after
  night 12) five second year town event variants with the same
  guests a year on, returning arc continuation lines for all 24
  named passengers, a journal year page and the valley year named
  on the ticket; a named conductor cottage at Hearthcombe with six
  cozy upgrades (425 coins) shown in the dawn scene, put away or
  shown again, plus a small rest bonus choice (Deep Rest, Hearth
  Tea, Porch Dawn); Steam and itch store copy and capsule
  composition drafted in docs/STORE.md from in-game art only, no
  upload. Docs, dist and zip rebuilt for R21. Save codes stay TP14,
  R1 to R20 saves load unchanged.
- R20 milestone consolidation: full audit of every system, guide
  key, ledger page and button with findings fixed (no silent dead
  keys, H, F and photo on the ticket, L mid night explains itself);
  Maren quick toss, mail contract and terminus bonuses verified
  individually in a real Night Mail night; Ivo curve call and front
  burn verified in motion; favour dialogue ducks ambient sound
  deeper, perk unlock chime, gentle weekly best fanfare, no
  stationmaster voices; name plate in the livery frame on every
  car and a town badge in each stationmaster portrait. Docs R1 to
  R20, dist and zip rebuilt for R20. Save codes stay TP14, R1 to
  R19 saves load unchanged.
- R19 relationships and identity: three favours in a town unlock
  its small town perk for good (Agnes stores 10 percent less, Ivo
  forecast and front burn eased with earlier curve calls, Celeste
  comfort +3 at arrivals and notes cap 3, Maren mail pay up, Odell
  8 coins at dawn), named on the platform plate; train name and
  six livery stripe colours in the ledger, name plate on every car
  and title ticket, cosmetic, per conductor, in save codes; weekly
  challenge seed from the ISO calendar week, one click apply in
  the journal, local best result per seed recorded at dawn, no
  server. Dist and zip rebuilt for R19. Save codes stay TP14.
- R18 towns deepened, no sixth station: five named stationmasters
  on their platforms (Agnes, Ivo, Celeste, Maren, Odell) with
  dialogue portraits and one reputation gated favour a night each
  (gates 2, 4, 7, 10, 13; O to talk; priced choice, first favour
  in a town raises reputation); conductor wardrobe in the ledger
  (six coats, six caps, cosmetic only, worn in cutaway and
  portrait, per conductor); journal night recap copyable text and
  printable achievements summary, no external requests; dist and
  zip rebuilt for R18. Save codes stay TP14.
- R17 input and packaging: the eight driving keys remap in the
  pause card and Guide page with conflict detection, reset, per
  conductor persistence and prompts that follow; standard desktop
  gamepad for walk, throttle, interact, depart, brake and pause
  with prompts switching to the device in hand and guarded access;
  an offline zip ready `dist/` package verified playing from a
  file on disk. Save codes stay TP14.
- R16 hardening: playthrough matrix to dawn for fresh Cozy, Brisk,
  Night Mail, Grand Tour and second line; headless Chromium browser
  matrix with zero console errors and zero external requests
  (Firefox and WebKit unavailable in the build environment, not
  claimed); accessibility audit with contrast fixes; performance
  and payload budget report; README, CHANGELOG, brief and sources
  finalised.
- Hard rules held every round: fully 2D side view pixel cutaway,
  no 3D, no Blender, no emojis, no em dashes, decisions over
  chores, desktop only, save compatibility R1 to R25, no external
  requests, authored art with CC0 and public domain recorded beds
  only (see `assets/SOURCES.md`).
- Still open, honestly: Matt's laptop frame rate and look govern
  over headless numbers and remain unverified until he plays the
  deployed build; the art lean settled in play as warm pixel
  cutaway; Firefox and WebKit behaviour is untested in this
  environment. Nothing is called excellent while those gaps stand.
