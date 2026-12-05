# Plan: tested presets in the starting-feeds menu (later, not started)

The idea (the user, 2026-12-05): the feeds a user finds with **Chipload Test** and keeps with **Save Result** show up
wherever plugins offer starting feeds. In QuickCut, the menu that now says Material · Average / Conservative /
Aggressive would also list the user's tested presets for the bit and material, and picking one fills in the feeds
from it instead of from the formula.

## Where the presets come from

Chipload Test already keeps saved results in its plugin settings: `GET /api/plugins/com.tmuka.chipload-test/settings`
returns `{ v, results: [...] }`, newest first, at most 100. Each result has: `material` (today the display name, e.g.
"Aluminum"), `tool` (e.g. "T1 1/4" Compression"), `dia` (mm), `flutes`, `rpm`, `feed` and `plunge` (mm/min), `depth`
(mm), `stepoverPct` (Stepover test only, else null), `chip` (mm/tooth), `note`, `date`.

Before this is used, Chipload Test should also save:
- `materialKey`: the `MATERIALS` key (`aluminum`), so matching doesn't depend on the display name. Older results map
  their name back to a key through `MATERIALS[k].name`.
- `toolNumber`: the Tool Library number (0 when there was none), so a preset follows the bit.
- `id`: a short unique id, so a plugin can remember which preset was picked.

No new storage: the results stay in Chipload Test's settings, and Chipload Test stays the only place to add, edit or
delete them. Other plugins only read them. If Chipload Test isn't installed, or has no results, nothing changes.

## In this library

Two functions, plain data in and out, so every plugin gets the same matching and the same numbers:

- `testedPresets(results, bit)`: the results that fit this bit and material, newest first.
  `bit = { dia, flutes, toolNumber, material }`. A result fits when the material matches and either the tool
  number matches (when both have one) or the diameter is within 0.05 mm and the flutes match.
- `presetFeeds(preset, limits)`: the preset in the same shape `startingFeeds` returns (`rpm`, `feedMm`, `plungeMm`,
  `stepMm`, `stepoverPct`, `chip`), held to the machine's limits like the formula is, plus `tested: true`. Depth or
  stepover the preset doesn't have (a Speeds result has no stepover) come from `startingFeeds` for the same bit.

Reading the settings stays in each plugin (it already has its own fetch and base URL); the library only works on the
data. It is still bundled and pinned at build time: the presets are data read at run time, never code.

## In QuickCut (first)

- The style menu (`#qc-feeds-style`) gets a **Tested** group under Average / Conservative / Aggressive, one option
  per preset that fits the current bit and material: e.g. "Tested · 18000 RPM, 1029 mm/min, 0.6 mm deep" with the
  note and date in its title.
- Picking one fills Spindle RPM, Feed Rate, Plunge Rate, Depth of Cut and (when the preset has it) Stepover, the
  same way picking a style does now, and is kept like the style is (`common.feedsStyle = 'tested:<id>'`).
- When the bit or material changes and the preset no longer fits, or it was deleted in Chipload Test, the menu
  goes back to Average and says so.

## Then the others

ncCAM, ncCut2D, Gears, Spoilboard Toolbox and CNC Tutor get the same menu once they use this library instead of
their own copies of `startingFeeds` (see the feeds-library line in the test kit's WORKING.md). Chipload Test
itself can offer a preset as the starting point for a Refine-style test.

## Open questions

- A preset for a different diameter of the same kind of bit: hide it (first version), or offer it scaled by chip
  load ("from 1/4" test")?
- Several presets for the same bit and material: list them all (newest first), or only the newest?
- Should a preset carry the style it was tested from, to show "tested, aggressive"?
- Check that a plugin dialog can read another plugin's settings on Pro and over Remote/VPN (the harness and the
  Pi's API allow it today).
