# Localisation readiness, BUILD R26

## Judgement

A partial second language ships: **Français (partiel)**, core
chrome only, labelled partial at the toggle itself. English
behaviour is the reference; a missing French key falls back to
English, and a missing English key shows the key itself, so a typo
is visible in play, never blank. Story, dialogue, prompts, toasts,
captions, ledger card names and descriptions, journal entries,
guide body text, canvas plates and the timetable ticket text stay
English in French mode. That is stated in the toggle note, in the
guide, and here. Nothing claims a full translation.

## Correction to the earlier audit

An earlier version of this doc described a wider R23 tranche:
166 keys, ledger card kinds and status lines, guide headings, word
of mouth words. That tranche was parked and is **not in the
shipped build**. R26 audited the table that actually ships and
corrected this doc to match it. The parked expansion was not
merged blind in R26 either; merging it needs its own round with
English identical assertions and a largest text French overlap
audit, as R22 had.

## What is extracted

One string table, `STRINGS` in `index.html`, keyed, with `t(key,
vars)` filling `{name}` slots. The choice is `save.lang`, kept per
conductor, carried in TP14 save codes, sanitised to English when
unknown. R1 to R21 saves and codes start in English, exactly as
they left. `document.documentElement.lang` and the page title
follow the choice.

Covered, 87 keys in English and 87 in French, parity clean, none
missing, none extra, counted by `tools/strings-r26.mjs` against
the shipped `index.html` (full output in
`screenshots/r26/strings-audit.txt`):

- HUD labels: comfort, word of mouth, engine stores, coal, water,
  sand, LOW, EMPTY, throttle, brake on, curve warning.
- Title chrome: tagline, Begin or Continue, punch your ticket,
  Ledger and cars, How to play, timetable mode names and their
  small lines, modes aria label.
- Pause card: heading, note, resume with the bound key, quit, and
  every settings row including Language.
- Ledger: all seven tab names, the page introductions for shop,
  wardrobe, house, journal and guide, end of the line and between
  nights headings, again and back buttons, foot notes, admire.
- Settings labels and values (compact to largest, on and off, full
  sway, gentler, as painted), sound on and off, tonight and
  tomorrow, setting kept toasts, dialogue carry on line, hint
  dismiss button, language name and partial note, page title.

Not covered, plainly: everything else. That includes the R26
ticket itself (next due line, forecast line, full ticket detail,
stub foot), every contextual prompt and onboard hint body, all
toasts except the setting kept pair, captions, dialogue and
choices, contracts, town events, stationmaster favours, ledger
cards, journal, calendar, guide headings and body, canvas signs
and plates, and the night recap. In French mode those surfaces
read English, exactly as the partial label says.

Toggle places: pause card and ledger settings row. Both are real
buttons, keyboard and gamepad reachable, named with the partial
note.

## String audit counts, BUILD R26

From `tools/strings-r26.mjs`, run against the shipped
`index.html`. Literal counts are source counts, not unique player
facing strings, and categories overlap by design.

- String table: 87 English keys, 87 French keys, none missing,
  none extra. `t('...')` call sites with a literal key: 49, plus a
  handful of dynamic key builds for tabs, modes and values.
- All string literals in the file: 7636, including ids, colours,
  keys and both languages of the table itself. Prose like literals
  (two or more words, 12 or more characters): 2058, of which 1940
  unique, about 19341 words counted across English, French and the
  remaining inline text together.
- Where the remaining inline text lives, by call shape: 73
  `toast(` sites, 14 `caption(` sites, 40 canvas `fillText(`
  plates, 35 `innerHTML` assignments, 59 `textContent`
  assignments, 5 aria label sites, 145 dialogue `line:` fields,
  48 `desc:` fields, 133 `name:` fields. Card names and
  descriptions are the `name:` and `desc:` fields; priced choices
  inside dialogue are why dialogue goes last.
- Hard rules in the same audit: zero em dashes, zero emoji range
  codepoints, one external http reference (the svg xmlns data uri
  favicon).

So the core chrome is extracted and the long tail is story and
ledger content, roughly nineteen thousand words of it. That is the
honest size of a full translation, and it is a writing job, not a
refactor: dialogue carries jokes, names and priced choices that
must stay exact in any language.

## How a full language would land, later

1. Extract by surface, in play order: prompts and hints, toasts and
   captions, the ticket, ledger cards and journal, then dialogue
   and story. Each surface keeps English identical, asserted like
   R22. The parked tranche can be mined for wording, but it lands
   surface by surface with its own assertions, never merged blind.
2. Numbers, coins, minutes and station names stay untranslated;
   plural and word order go through `t()` vars, never string
   concatenation across languages.
3. Canvas plates (station signs, car name plates, curve and stores
   labels) are the hard surface: fixed pixel widths, small caps,
   no wrapping. Budget a composition pass per language there.
4. A language is only named without "(partiel)" when dialogue,
   ledger and plates are done and a largest text overlap audit
   passes in that language.

Until then: English complete, French core chrome, partial said
out loud.
