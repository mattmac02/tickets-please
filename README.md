# Tickets, Please, BUILD R22, offline copy

A fully 2D, side view, pixel art night train game. You are the
conductor of one small train crossing the valley at night: punch
tickets, pour tea, serve dinner, dim the sleeper lamps, mind the
curves in fog, snow, aurora and rain, keep the timetable you chose,
and spend the night's takings on cars and fittings that appear on
the train at once, labelled. Every town has its stationmaster on the platform
(O to talk, one small reputation gated favour a night; three favours
in a town unlock its small town perk for good), the ledger Wardrobe
page names your train, paints its livery stripe and sells cosmetic
coat and cap colours, and the journal holds a weekly challenge seed
with a local best per seed, a copyable night recap and a printable
achievements summary. From the second valley year every town runs
a new variant of its night and returning passengers carry their
arcs on, and the ledger House page furnishes your cottage at
Hearthcombe, shown in the dawn scene, with a small rest bonus
choice. R22 adds a partial French core for the menus, labelled
partial, with story in English, and recomposes the dawn house
whole inside the frame.

## Play offline

Keep this folder together and open `index.html` in a desktop
browser. No build step, no server, no external requests: the page
and `assets/audio-data.js` are the whole game. It also runs from
any static host exactly as it stands, which is the itch.io shape:
zip this folder's contents with `index.html` at the top level.

Progress saves in the browser you open it with. A save made from a
file on disk and a save made on a website live in different browser
stores, so use the save code in the ledger journal to carry a
conductor between them. R1 to R21 saves load and migrate in place
as conductor one, starting on the Cozy timetable, the Valley Night
in brass until you name her.

Desktop only, no touch controls.

## Controls

Defaults, all remappable in the pause card and the ledger Guide
page, kept per conductor, with conflict detection and reset:

- A/D or Left/Right: walk the cars
- E or J: talk, punch, pour, serve, dim the lamp
- W/S or Up/Down: throttle. Space or B: brake
- Enter: depart. 1 to 4: choose in dialogue and decisions
- Esc or P: pause and settings
- T: stores at stations, timetable on the ticket
- C: contract at Bramblewick. G: town or grand tour at its stop
- Q: tend the cars. N: Night Mail exchange at a stop
- O: stationmaster at a stop. R: emergency stores when running low
- L: ledger on the ticket and at dawn. Tab: turn the ledger page
- V: tonight's sky. M: sound. Minus/equals: volume
- H: hide HUD. F: gentler lightning. X: dismiss hints
- 0 or F9: photo moment, any key resumes

Gamepad, standard desktop mapping: left stick or dpad walk, dpad
or stick up and down throttle, Pad A interact and confirm, Pad Y
depart, hold Pad B or a trigger to brake, Pad Start pause. In
menus the dpad moves the brass focus, Pad A confirms, Pad B puts a
card down. Prompts follow the device in hand. Priced decision keys
stay on the keyboard, and every decision card is clickable.

The whole game plays from the keyboard alone, with a visible brass
focus in every menu. Settings in the ledger and pause card, all
persisted per conductor: text size, HUD size, reduced motion,
captions, quality, gentler lightning, language (English, or partial French core
menus) and your eight driving keys.

## Contents

- `index.html` the game, BUILD R22
- `assets/audio-data.js` recorded sound beds, loaded after the
  first click so the title stays fast; without it the synthesis
  mix carries the night alone
- `README.md` this page
- `LICENCE-AND-SOURCES.md` licences and full sound provenance
