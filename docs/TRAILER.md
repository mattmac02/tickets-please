# Tickets, Please, trailer storyboard and capture, BUILD R25

Draft only. Nothing here has been uploaded anywhere. The capture is
in-game only: no external assets, no generated painting, no third
party music or footage. R25 recaptures the picture on the current
build: capture script `tools/trailer-r25.mjs`, output
`screenshots/r25/trailer-30s.webm` (1280 x 720, silent), keeping
the R23 audio and captions approach. `tools/trailer-audio-r25.mjs`
muxes the game own sound under the silent capture, output
`screenshots/r25/trailer-30s-audio.webm` with burned captions and a
sidecar `trailer-30s.srt`. One frame per shot and a contact sheet
stay with the R25 capture. The R22 picture and R23 audio edit are
superseded; the quiet title, first minute and decluttered station
signs are what the trailer now shows.

## How the capture is made, honestly

Seeded saves are setup only (full train, second year, furnished
house). Shots 1 to 7 are driven with real keyboard and mouse input
through the shipped build. Shot 8, the dawn house, is placed at the
terminus the same way the station audit frames it, because a real
night to dawn runs minutes, not seconds; real-input dawn proof is
the playtest dawn section, and the frame is labelled staged wherever
it is used. Cuts at 13s and 20s reload to the ticket. The whole
sequence is timed to 30 seconds of wall clock.

Playwright video carries no audio track, so the audio script builds the track
from the shipped game own sound and muxes it with ffmpeg. The beds
are the recorded beds decoded from `assets/audio-data.js`
(provenance in `assets/SOURCES.md`, public domain and CC0):
crickets under shots 1 to 2, the train bed under shot 3, hearth
crackle under shots 4 to 5, crickets again under shot 6, hearth
quiet under shot 7, dawn birds with distant bells under shot 8.
Over them sits the original winter music box motif from the game
code, same notes, root, step and harmonic decay, ducked under the
dialogue and pause shots, with soft original coin and bell cues at
the ledger and dawn cards. No copyrighted music, same rule as the
game. The mix is loudness measured and normalised: see
`screenshots/r25/trailer-audio.txt` for the integrated LUFS and
true peak of the mix and of the final file. Captions are the shot
list cards below, burned in with libass and also shipped as the
sidecar srt, so either can be judged. Honest limits: the beds
are looped and faded to the shot timing, not recorded from a live
playthrough of these exact shots, and shot 8 is staged placement,
labelled as such. Nothing uploaded.

## Shot list, 30 seconds

| Time | Shot | What the viewer sees | Caption card for the edit |
| --- | --- | --- | --- |
| 0:00 to 0:04 | Quiet title, slow pan along the lit cutaway | The whole train warm against the indigo night, one punched ticket to begin | Tickets, Please |
| 0:04 to 0:08 | Bramblewick platform, conductor walks the cars and punches a ticket, dialogue opens | Every passenger visible at once, a face and a story, not a menu | Punch tickets. Pour tea. Listen. |
| 0:08 to 0:13 | Departure, throttle up, valley run with gauges live | Speed, coal, water and sand in brass and paper, parallax valley | Mind the curves in fog and snow. |
| 0:13 to 0:17 | Ledger House page, six cottage upgrades and the rest choice | Spend the night takings on home, shown at dawn | Furnish the cottage at the end of the line. |
| 0:17 to 0:20 | Journal year page | Second year variants, returning arcs, stamps | Five towns. A second year. Everybody remembered. |
| 0:20 to 0:24 | Stationmaster dialogue on the platform | A named neighbour, a priced favour choice | Decisions, not chores. Every price in the open. |
| 0:24 to 0:27 | Pause card, settings and keys | Text and HUD sizes, captions, reduced motion, remappable keys, language | Keyboard only. Captions. Your keys. |
| 0:27 to 0:30 | Dawn at Hearthcombe, HUD off, conductor house whole in frame | First light, lit windows, quilt and garden, train at rest | Everybody home by morning. |

End card, held over the last frame in the edit only, not baked into
the capture: "Tickets, Please. One small night train. Desktop.
Wishlist" with the store name left blank until Matt picks the
release shape. No price, date or platform claim is made here.

## Rules the trailer keeps

- Fully 2D, side view, pixel art, exactly as played. No top-down,
  no 3D, no mockup shots.
- HUD on for play shots, HUD off only on the dawn closer, matching
  the store screenshot rule in `docs/STORE.md`.
- No emojis, no em dashes, in captions or cards.
- Nothing uploaded. Upload, store page and end card wording wait
  for Matt.

## Re-capture

`node tools/trailer-r25.mjs` rebuilds the silent video, frames and
marks from the current `index.html`. If a shot drifts (dialogue
timing, boarding), the frame marks in `trailer-capture.txt` show
it; fix the waits, never fake the frame.
`node tools/trailer-audio-r25.mjs` rebuilds the audio mux, burned
captions, sidecar srt and loudness log from the silent capture and
the shipped beds.

## R25 recapture verification

Recaptured on BUILD R25 after the sign declutter was verified:
`screenshots/r25/trailer-30s.webm` is 8,406,314 bytes silent,
`screenshots/r25/trailer-30s-audio.webm` is 5,164,495 bytes,
30.008 seconds, 1280x720 vp8 video with an opus audio track
(ffprobe), final loudness integrated -16.72 LUFS, true peak
-1.35 dBTP (`screenshots/r25/trailer-audio.txt`), eight card
sidecar `screenshots/r25/trailer-30s.srt`, frame marks in
`screenshots/r25/trailer-capture.txt`, zero page or external
errors. The 30 second clock starts once the title is up, so a slow
headless load does not stretch the shots. Shot 8 dawn placement
stays staged and labelled. Nothing uploaded.
