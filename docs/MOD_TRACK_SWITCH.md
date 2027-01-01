# Track switch on PAD BANK (mod)

Makes **PAD BANK** pick tracks quickly, and **SHIFT** + **PAD BANK** do what
PAD BANK did before (the page's bank). Built on the reviewed runtime source;
no engine or project-file format changes.

## What it does

| Control | Does |
| --- | --- |
| **PAD BANK** (tap) | The next used track, round the 16. The notice shows `Track N`. With no other used track it goes to the next track by number (so a new project can be filled from the type cards). |
| **SHIFT** + **PAD BANK** (tap) | The page's bank, forward, as a plain PAD BANK tap did on 0.5.0. |
| **PAD BANK** held + pad | Any track 1–16, as before (empty ones too). |
| **PAD BANK** held + wheel or **−** / **+** | The bank before or after, as before. |

What SHIFT + PAD BANK steps, page by page (all unchanged from 0.5.0's plain
tap):

| Page | SHIFT + PAD BANK |
| --- | --- |
| Stage, kit track (and Drums / Prog layouts) | The kit's bank A–H (Drums A–D, Prog A–C); notice `Bank X` |
| Stage, Roll on a synth | The pads an octave up (held PAD BANK + wheel / − / + goes up or down) |
| Sequences, Patterns, Scenes; SEQ held | The bank of patterns A–H |
| Song (stock profile) | The bank of patterns A–H |
| Song | Every lane, or the selected track's again |
| Pad FX | The next bank of punches |
| Mixer | The tracks, or the submixes, buses, input and master |
| Chop | The next 16 slices (TO PADS sheet: where the slices start) |
| Step Edit, sounds on the pads | The bank of sounds |
| Time Correct with **B2 GROOVE** held | The bank of grooves/patterns |

Selecting an empty track (the no-other-used-track fallback) on Stage opens its
new-track type cards, as picking it with PAD BANK held does; on the Mixer it
stays on the mixer.

The stock profile (`app_profile().stock_controls`, the separate stock-style
app built from this code) keeps a plain tap stepping the bank, SHIFT the
previous one.

## Changed files

- `runtime/src/rhythmer/shell/pad_bank.cpp`, `pad_bank.h`: the tap split into
  `step_pad_bank(c, way)` (all the old branches, now SHIFT + tap in Rhythmer)
  and `next_track(c)` (next used track; notice `Track N`); Roll octave on a
  synth also on held PAD BANK + wheel / − / +.
- `runtime/src/rhythmer/pages/roll_page.cpp`, `pages/pages.h`,
  `runtime/src/rhythmer/shell/mixer_channels.h`, `ui_state.h`: comments.
- `docs/`: the pages that named PAD BANK's bank tap now say SHIFT + PAD BANK.

## Install

The same ARM64 `sample-base` as the ARP mod, at
`autorun/mods/Rhythmer/autorun/rhythmer/sample-base` on the card (keep
`SHA256SUMS` beside it in step with the new file).
