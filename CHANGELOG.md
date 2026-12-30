# Tickets, Please, changelog

One small night train, built in numbered rounds. Every round keeps
older saves working: R1 to R25 saves load and migrate in place.
Desktop only, fully 2D, side view, no external requests.

## BUILD R26, one readable ticket

- Coordinator inspection of the R25 veteran frame found the station
  signs clear but the timetable ticket top left still a dense wall
  of tiny text: forecast, weather front, town perk, night mail
  tally, contract, tonight event and boarding list at 11.5px,
  ticket bottom at 255px covering the sign top at 197px in the
  Night Mail short of stores audit frame. At largest text R25
  capped the forecast at 11.5px, against the largest text setting.
- Hierarchy on the stub: station and clock 20px, next due 14.5px
  with the due time in tabular bold, one forecast line at 13.5px
  (hazard, about coal and water, red short of stores or speed cap
  warning on the same line), route strip 12.5px, stub foot 12px
  naming the fold key. Dawn keeps its one dawn line.
- The rest folds into the full ticket behind I at 13px: weather
  front, Ivo Lantern Forecast perk line, night mail tally, contract,
  tonight event or grand tour, and the boarding list with new
  faces, same words as before, nothing deleted. I folds it away;
  the stub foot says which. I is reserved in key remapping, named
  in the pause keys and the guide, explained on the title, and on
  night one it explains the full ticket returns at Fogmere.
- Largest text cap removed. Collapsed stub ends above the station
  sign at standard and largest text, 1280x720 (bottom 150 and 175,
  sign top 197) and largest 1024x640 (bottom 186, sign top 190).
  Tradeoff: at 1024x640 largest text the ticket steps down part
  way, forecast 15px and station 21px, still above standard size,
  instead of the full 1.3 step. At 1280x720 largest is full size.
  Expanded, the full ticket covers the sign while open, by design.
- Audited all five stations, all four driving legs and dawn,
  standard and largest, both desktop sizes, before and after pairs
  plus expanded frames in screenshots/r26. Night one quiet HUD and
  sub line unchanged, title and prompts untouched.
- French expansion tranche from the parked partial was not merged.
  docs/LOCALISATION.md now audits the shipped partial honestly:
  87 English keys, 87 French keys, parity clean, core chrome only;
  the earlier R23 tranche claims in that doc were not in the
  shipped build and are corrected there.
- Saves compatible: R1 to R25 saves load unchanged, save codes
  stay TP14. A pre-R26 keybind that claimed I for a driving action
  sanitises back to that action default, since I now unfolds the
  ticket.

## BUILD R25, one sign per station

- Coordinator inspection of the R24 first station frame found the
  remaining clutter: bunting flags and jam jars over the
  Bramblewick sign, a clipped FAIR TONIGHT banner behind the
  arrival toast, the word of mouth board and BRAMBLE FAIR poster
  stacked beside it, a VALLEY NIGHT plate on the engine roofline
  and the stationmaster name plate crowding the platform end.
- One station name sign per platform, centred clear of the Fogmere
  water tower, never overlapped by bunting, lantern halos or event
  props. Bunting hangs in the clear sky left of the sign and right
  of the notice board; themed props gather over the station
  building roof on the left.
- The red event banner is merged into one platform notice board:
  word of mouth notes and brass stars over tonight event line,
  second year variants named in that line, grand tour named there
  too. The event itself is unchanged, still G at its stop, still
  in the timetable ticket. On a first night the board defers with
  the quiet HUD and returns at the first arrival.
- The duplicate engine roofline name plate is merged into the two
  line plate every car carries, engine included, so the
  stationmaster plate and its perk line collide with nothing. The
  water crane plate hangs small under the crane arm, clear of the
  board, the conductor house windows and the stationmaster.
- Arrival toast sits in the clear sky between timetable and purse
  when that gap fits, above every sign; when it does not, it docks
  under the purse small enough to end above the board header. At
  largest text the forecast and route strip hold standard size on
  a wider timetable ticket, so the stub ends above the station
  sign at 1280x720 and 1024x640. Audited all five stations at both
  sizes, largest text, before and after pairs in screenshots/r25.
- No function deleted, title untouched, first minute prompts
  untouched. Saves compatible: R1 to R24 saves load unchanged,
  save codes stay TP14.

## BUILD R24, first minute clarity

- Title untouched from R23. The audit after Begin found the first
  night hint tag had no base style and hid unstyled behind the
  timetable, while the contextual prompt duplicated it, the controls
  wall and six line forecast ticket crowded the frame, and the
  contract card auto-opened and blocked walking before the player
  had punched a ticket.
- One prompt at a time: the hint is now a punched paper ticket at
  the foot of the screen, steps named and directional (walk left,
  punch a named ticket, optional tea for a named passenger, depart,
  throttle, hold brake), with a boarding wait step so no moment is
  promptless. The contextual prompt waits behind a hint; warnings
  (curve, skid, platform) take the stage and hand it back.
- Quiet first HUD: forecast, route strip, word of mouth, controls
  wall and build stamp wait until the first arrival; gauges appear
  when driving starts; the full ticket returns at Fogmere while the
  train is stopped. Start, depart and arrival toasts say one thing
  each on night one.
- Contract and town event cards defer on night one (still on C and
  G before the bell), and return exactly as before from night two or
  after X dismissal. Departing without punch or tea settles those
  steps; tea and chat stay optional. Veterans unchanged.
- Saves compatible: R1 to R23 saves load unchanged, save codes stay
  TP14. Trailer audio file verified and documented in
  `docs/TRAILER.md`; French expansion stays parked, not merged.

## BUILD R23, one quiet title screen

- Matt verdict on the deployed R22 starting screen: incredibly
  confusing and overwhelming. This round is the title fix only, on
  the R22 base. The first screen now shows only the game title, one
  line of vibe, the train art breathing behind, one obvious primary
  action (Begin the night, or Continue when this conductor has
  progress), and two quiet secondary links: Ledger and cars, and
  How to play. The build stamp stays in the corner.
- Moved, nothing deleted: the Cozy, Brisk and Night Mail choice,
  tonight route and unlock explanation, season, sky, town event and
  seed sit at the top of How to play (the ledger Guide page), above
  the controls; T on the title still cycles the timetable with a
  toast. Conductor save slots with rename and delete live at the
  top of the ledger Journal, with a Conductors link in How to play.
  The saved summary and its recovery and storage warnings are in
  the ledger summary. Ledger and cars opens the Cars page; closing
  How to play returns straight to the title.
- Keyboard: Enter or Space begins, focus starts on Begin and stays
  visible, Tab order is Begin, Ledger and cars, How to play.
  Largest text at 1024x640 keeps the vibe line and both links and
  fits without overlap or scroll, French included.
- Saves compatible: R1 to R22 saves load unchanged and keep their
  current timetable as the preselected default. Save codes stay
  TP14. A cancelled partial R23 (wider French tranche, trailer
  audio, fuzz hunt) is parked and is not in this build.

## BUILD R22, trailer, language and final polish

- Trailer and storyboard: `tools/trailer-r22.mjs` records a 30
  second in-game capture sequence, eight shots from the shipped
  build with real input on seeded setup, the dawn closer framed and
  labelled staged, plus one frame per shot and a contact sheet.
  Shot list, caption cards and sound cues for the edit are in
  `docs/TRAILER.md`. No external assets, no upload, no price or
  date claim.
- Localisation readiness: core chrome strings extracted to one
  keyed table, 87 keys, English identical to R21 and proven so.
  A partial French core ships with it, labelled "Français
  (partiel)" at the toggle in the pause card and ledger settings:
  HUD labels, title chrome, pause card, ledger tabs and page
  introductions, settings labels and values. Story, dialogue,
  ledger cards and canvas plates stay English in French mode, said
  out loud. The choice is kept per conductor, carried in save
  codes, and sanitised to English when unknown. String audit
  counts, including the roughly nineteen thousand words still
  inline, are in `docs/LOCALISATION.md`.
- Sixth station, design only: `docs/SIXTH-STATION.md` prices a
  cliff halt beyond Hearthcombe against the shipped night, legs,
  dues, fares, stores, calendar gating, camera composition and the
  house at dawn, with three options for Matt. Not built, no save
  field, no store claim. Recommendation on paper: no sixth
  station, deepen the five towns.
- Final polish: the conductor house at dawn sat partly cropped at
  the right edge, roof to x 485 on a 480 canvas. The house is
  recomposed whole inside the frame, roof ending at 473 and garden
  at 469, the dawn sun rises beside the house instead of behind
  its plate, and both capsules are recomposed from the new dawn
  frame and crop-checked.
- Guide, README, brief status, store draft, dist and zip rebuilt
  for R22. Save codes stay TP14; R1 to R21 saves and codes load
  unchanged, gaining English.

## BUILD R21, the second year and the conductor house

- Second year content: the valley year is twelve nights counted
  from nights brought home. From year two every town runs its
  second year town event variant, Bramble Fair champion rematch,
  Market Night lantern parade, Observatory comet return, Moth
  Festival lead moth and Hearth Supper with your named chair, same
  guest a year on, new flavour and priced choices, Second Year
  ribbon in the station dressing. Year one nights are unchanged.
  A night seed still picks which event and faces ride; the year is
  the conductor real year, never the seed.
- Returning arcs continuation: all 24 named passengers greet a
  returning conductor in year two with where their story went over
  the year, stubbed a returning passenger, second year, and
  remembered for the journal. The journal gains a year page: year
  standing, nights and years completed, the five variants, arcs
  met by name and the house summary. The calendar label and ticket
  now name the valley year.
- Conductor house at Hearthcombe: a named cottage at the platform
  end, tall enough to read over the train roof in the dawn scene.
  Six cozy upgrades in the new ledger House page, window boxes 40,
  porch lanterns 50, garden gate 60, wood stove 75, reading nook
  90, quilted guest bunk 110, 425 in all, each shown on the house
  at once and put away or shown again with a press. Cosmetic, plus
  one small rest bonus choice that wakes with the first upgrade:
  Deep Rest halves curve, skid, gust and hard arrival comfort
  losses, Hearth Tea at Dusk starts the tender with 10 more coal
  and water to its cap, Porch Dawn pays 6 coins at dawn. Free to
  change, named in the dawn summary, recap and achievements.
- Store draft: Steam and itch.io copy in `docs/STORE.md`, short
  and long descriptions, features, tags, accessibility and system
  notes, and a capsule composition built from in-game screenshots
  only. Nothing uploaded; price and release shape undecided.
- Guide, README, brief status, dist and zip rebuilt for R21.
- Save codes stay TP14; R1 to R20 saves and codes load unchanged,
  gaining the plain cottage and Deep Rest sleeping until the first
  upgrade. Corrupt house data is sanitised on load and import.

## BUILD R20, milestone consolidation and the full audit

- Full audit, walked end to end with real input: every system
  reachable, every key in the guide answers in its moment and
  explains itself in plain ink out of it (no silent dead keys on
  the ticket or the night; H, F and the photo moment now work on
  the ticket too, L mid night says where the ledger waits), every
  ledger page turned by Tab and click, and every enabled visible
  button inventoried, named and pressed where safe, with
  destructive paths (conductor delete, second line, save import)
  confirmed and cancelled. Findings fixed in this round.
- Maren Paper Wing Post verified individually in a real Night Mail
  night: quick toss pays 8 not 6, the mail contract pays its
  adjusted base plus Maren 5 on top (observed 37: half of 64 after
  a late arrival and a town event bonus, plus 5), terminus mail
  pays 18 with the Maren 4 named, against a no perk quick toss at
  the plain 6.
- Ivo Lantern Forecast verified in motion on a front leg: the
  curve is called over 300 metres out with the perk and under 300
  without, and front leg burn between 120 and 320 metres is less
  with the perk, near the 1.06 to 1.12 ratio the forecast promises.
- Sound, no stationmaster voices: ambient beds and the music box
  duck deeper under favour dialogue (bus 0.26, music 0.18) than
  ordinary conversation (0.42, 0.32), a town perk unlocks with a
  soft three note chime, and a new weekly best earns a gentle
  four note fanfare, once. All captioned, all under M mute and
  the volume keys.
- Art: every car now carries the same two line name plate, train
  name over car label, framed in the chosen livery colour, with
  the larger engine plate in the same hand; livery stripe on
  every skirt and roofline as before. Each stationmaster wears a
  small town badge in their dialogue portrait: jam jar, lantern,
  comet, paper wing, hearth.
- Docs finalised for the milestone: this changelog R1 to R20,
  README, guide page, offline dist package and zip rebuilt for
  R20 with index at the top level, verified playing from a file.
- No save format change. Save codes stay TP14; R1 to R19 saves
  and codes load unchanged, gaining nothing they did not have.

## BUILD R19, town perks, your train, the weekly challenge

- Stationmaster relationships: three favours in a town unlock that
  town small perk for good, named on a second line of their platform
  plate and in their dialogue. Agnes Jam Tin Prices (station stores
  10 percent less), Ivo Lantern Forecast (front legs burn less,
  forecast use eased, curves called earlier), Celeste Star Chart
  Calm (comfort rises 3 at every arrival, comfort notes cap 3 not
  4), Maren Paper Wing Post (mail exchanges pay 2 more, terminus
  mail 4 more, a mail contract 5 more) and Odell Hearth Dawn (8
  coins at dawn). The favour tally is the persisted record, so an
  R18 save with three favours already holds the perk. Balanced
  small: one perk is worth a few coins or comfort a night.
- Train name and livery in the ledger Wardrobe page: name your
  train (18 characters, plain ink validation), the name rides a
  plate on the engine and the title ticket, and six livery stripe
  colours run every car skirt and roofline. Cosmetic only, free to
  change, persisted per conductor slot, kept on a second line, and
  carried in save codes. Unnamed trains are the Valley Night in
  Valley Brass.
- Weekly challenge seed in the journal seed box: a deterministic
  ISO calendar week seed (for example week-2026-w53) worked out on
  this machine, displayed with its week dates, applied in one
  click as the night seed and printed on the ticket. Bringing that
  seed home to dawn records a local best result per seed (coins,
  comfort, timetable, night) in the journal, past weeks listed.
  No server, no external requests.
- Offline `dist/` package and zip rebuilt for R19, index at the top
  level, verified playing from a file on disk.
- Save codes stay TP14; R1 to R18 saves and codes load, gaining the
  Valley Night in brass and no weekly best until a weekly seed
  night comes home. Corrupt train names, liveries and weekly bests
  are sanitised on load and import.

## BUILD R18, stationmasters, wardrobe, the night recap

- No sixth station; the five towns deepen. Agnes Thistledown
  (Bramblewick), Ivo Lark (Fogmere), Celeste Vane (Starfall), Maren
  Vale (Mothlight) and Odell Hart (Hearthcombe) stand on their
  platforms with name plate, lamp and favour bubble. Press O at a
  stop to talk, with their own dialogue portrait. At reputation 2,
  4, 7, 10 and 13 along the line each offers one small favour a
  night: a priced choice of minutes against coins, comfort or
  stores, deferrable, declining free, never a chore. The first
  favour in each town raises reputation by one. Tallies persist per
  conductor and ride in save codes; the dawn summary names them.
- Conductor wardrobe in the ledger: six coat colours and six cap
  colours, navy owned from the first night, the rest 25 to 65 coins.
  Buy and wear at once, re-equip owned pieces free, number keys 1
  to 9 on the page, portrait preview on the page, worn in the
  cutaway. Cosmetic only, no stats, kept per conductor and on a
  second line.
- Achievements export in the journal: a copyable plain text recap
  of the last night brought home (fares, arrivals, contract, town
  event, favours, stamps, keepsakes, wardrobe, calendar, seed) with
  a selected text Ctrl+C fallback when the clipboard is refused or
  missing, and a printable journal summary of stamps, favour
  tallies and wardrobe through the browser print dialog. No
  external requests.
- Offline `dist/` package and zip rebuilt for R18, index at the top
  level, verified playing from a file on disk.
- Save codes stay TP14; R1 to R17 saves and codes load, gaining the
  navy uniform, empty favour tallies and no recap until next dawn.
  O and number keys 8 and 9 join the reserved remap keys, so a bind
  on those keys returns to its default.

## BUILD R17, your keys, a gamepad, an offline copy

- Key remapping in the pause card and the ledger Guide page: walk
  left and right, interact, throttle up and down, brake, depart
  and pause. Choose a job, press the new key; conflicts with other
  jobs and fixed menu or decision keys are refused with the reason
  in plain ink, reset restores the defaults, and binds are kept
  per conductor slot and carried in save codes. Every prompt,
  hint, dialogue footer and guide line follows the chosen keys.
  Arrows, J, B and P remain quiet alternates unless claimed.
- Gamepad on desktop, standard mapping: left stick or dpad walk,
  dpad or stick throttle, Pad A interact and confirm, Pad Y
  depart, hold Pad B or a trigger to brake, Pad Start pause, dpad
  focus in menus, Pad B puts a card down. Prompts switch to pad
  names while the pad is in hand. A browser that refuses gamepad
  access loses only the pad, never the night.
- Offline package in `dist/`: index, the audio bundle, a README
  and licence and sources, zip ready with index at the top level,
  no external requests, plays from a file on disk.
- Save codes stay TP14; older codes import and gain default keys.

## BUILD R16, release candidate hardening

- Full playthrough matrix to dawn in one build: fresh Cozy, Brisk,
  Night Mail, Valley Grand Tour and a second line night, with the
  numbers table in `screenshots/r16/playtest-log.txt`.
- Browser matrix headless: Chromium verified end to end with zero
  console errors and zero external requests; Firefox and WebKit are
  not installed in the build environment and are reported honestly
  as unavailable, not passed.
- Accessibility audit: focus order on title, pause and ledger (Tab
  turns ledger pages, arrows move into cards and settings), every
  visible control named, canvas, dialogue, ledger, prompt, toast and
  caption semantics, contrast samples all at least 4.5 to 1 after
  darkening the brass and red text colours on paper, reduced motion
  honoured from the operating system on a fresh save, captions live,
  largest text fits 1024x640.
- Performance: cold load, click to playable, worst frame spike hunt
  with longtask observation, and a payload budget report. No proven
  hot spot needed optimising; frame work level with R15.
- Docs finalised: README, this changelog, brief status, sources.
  No gameplay, save format, seed or save code changes. Save codes
  stay TP14, so R14 and R15 codes still import.

## BUILD R15, title, music, faces, resilience

Title ticket recomposed with one quiet footer row and a one line
saved summary. Seasonal music box motifs, one original tune per
season, ducking under conversation, storms and running. Face traits
for all 24 named passengers in the cutaway and dialogue portraits.
Error resilience: missing or corrupt audio bundle falls back to
synthesis, unavailable browser saving runs the session in memory
with a plain notice, blocked WebAudio is a quiet night.

## BUILD R14, seed and save codes

Optional deterministic night seed per conductor, printed on the
ticket. Export and import save codes per slot with checksum,
confirmed overwrite and a kept-aside backup. Largest text title
heading crop fixed, Odette gained a request, final balance and
content audit (full catalogue 1,978 coins, about four good nights).

## BUILD R13, conductors, calendar, photo moments

Three independent conductor profiles with confirmed switching,
rename, delete and corrupt profile recovery. Twelve night seasonal
calendar with journal stamps and a summer sky. Photo moment on 0 or
F9. Six cross-talk pairs for the newer faces.

## BUILD R12, along the line

Four lineside vignettes, one per leg, captioned once and still
under reduced motion. Passenger cross-talk bubbles with an optional
join choice. Final art consistency pass: softer moon, legible
plates, palette folded to indigo, paper, brass and amber.

## BUILD R11, timetables

Optional Cozy, Brisk and Night Mail timetables on the ticket,
persisted, nothing locked away. One weather front crossing two
legs, a squall second hazard on the harder modes, per car comfort
notes that cap comfort until tended, and the ledger Guide page.

## BUILD R10, Valley Grand Tour

The Grand Tour for a legend conductor: every town in one night,
dawn ceremony, final journal stamp, free play after. First night
hints in play, balance audit, three night long session proof.

## BUILD R9, second night faces and town events

Six more passengers, town events with themed station dressing,
conductor growth tiers in the journal, noticeboard reputation,
audio ducking bus and compressor rebalance.

## BUILD R8, valley and interiors

Snow peaks, hillside town, Mothwater bridge, station silhouettes,
interior dressing and passenger idle animation raised toward the
mockups, with regression play after the visual round.

## BUILD R7, desktop accessibility and hardening

Keyboard only play with visible brass focus, captions, pause card
with controls, text and HUD sizes, reduced motion and gentler
lightning, small desktop windows, performance hardening.

## BUILD R6, journal and the second line

Engine tiers, per car fittings, one optional contract a night, the
journal with milestone stamps, and prestige: open a second line
with a perk, keeping journal, keepsakes and reputation.

## BUILD R5, recorded sound and dawn

Recorded public domain and CC0 beds from Wikimedia Commons, lazy
loaded after the first click, three night skies, and the dawn
ending over the terminus with the ledger at first light.

## BUILD R4, weather, stores, timekeeping

Forecast weather decisions (signal, ice, frozen pipe, loose
coupling, storm), coal, water and sand planned at the station
crane, emergency stores stop, early bonus and graduated late
penalties.

## BUILD R3, stories and requests

Passenger stories, wants and requests, tea and dinner service,
sleeper lamps, keepsakes, and dialogue portraits.

## BUILD R2, cars and reputation

Sleeper, dining and observation cars that appear on the train at
once, labelled, the route extending to Mothlight and Hearthcombe,
and reputation that raises fares and tips.

## BUILD R1, the night train

Side view pixel cutaway train, Bramblewick to Fogmere to Starfall,
walk the cars, punch tickets, throttle and brake against curve
signs, earn coins, upgrade, save and reload.
