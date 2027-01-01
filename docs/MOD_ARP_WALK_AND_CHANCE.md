# ARP Walk and step chance (mod)

Adds one arpeggiator mode and one arp page to Rhythmer OS 0.5.0. Built on the
reviewed runtime source; no engine or project-file format changes.

## What it does

**Walk** — a sixth arp mode on Stage's **ARP** page (**K1**): one step along
the run each time, up or down, turning at its ends. The held keys, octaves,
rate, gate and swing work as in the other modes. When the held keys change,
the walk re-anchors where Up would be and keeps going.

**ARP2** — a second arp page (Full only; Basic passes it over), the next press
of the B2 button on a plug-in, MIDI or keygroup track, between ARP and CHORD:

| Control | Does |
| --- | --- |
| **K1** | **PROB**: the step's chance, 0–100 %. Below 100 a step may stay silent; the run keeps its shape. |
| **K2** | **GATE** (as on ARP). |
| **K3** | **HOLD** (as on ARP). |
| **SHIFT** + **K1** | The arpeggiator on or off. |

*Arp to notes* gives each written note the same chance (`Event.chance`), so
the recorded pattern keeps the randomness after the arp is gone.

The chance is per track and starts at 100 %. It is not saved with the project,
as the arp's other settings are not.

## Files

| File | Change |
| --- | --- |
| `runtime/core/src/rhythmer/engine/arp.h` | `ArpMode::Walk`, `probability`, `walk_at`/`walk_dir`, the gate in `next()` |
| `runtime/core/src/rhythmer/engine/engine_host.cpp` | loads `probability` into the slot; `Type::Arp` sub 6 |
| `runtime/core/src/rhythmer/model/project.h` | `Track::arp_prob` |
| `runtime/core/src/rhythmer/model/note_edits.{h,cpp}` | `arp_events()` takes the chance and writes it on each note |
| `runtime/core/src/rhythmer/engine/engine_info.{h,cpp}` | `StageKind::ArpProb`, the `ARP2` page in the three B2 cycles |
| `runtime/src/rhythmer/shell/bindings.{h,cpp}` | `Kind::ArpProb`, the ARP2 cards, ARP's mode range, ARP's own layout: **K1** mode, **K2** on or off, **K3** hold on the first page (the rate, octaves and gate under Shift) |
| `runtime/src/rhythmer/shell/context.cpp` | `Kind::ArpProb` applies and sends; `set_arp()` syncs it |
| `runtime/src/rhythmer/shell/undo_scope.cpp` | the chance undoes with the arp's values |
| `runtime/src/rhythmer/pages/common.cpp` | the PROB card |
| `runtime/src/rhythmer/shell/features.h` | Basic passes ARP2 over |
| `runtime/src/rhythmer/shell/note_jobs.cpp` | *Arp to notes* passes `arp_prob` |
| `runtime/tests/rhythmer.cpp` | Walk's steps, the chance's rates, the B2 cycle checks |

## What the suite found beside the mod

Running the shell test suite against the released 0.5.0 source surfaced
places where the tests and the code disagreed (the suite aborts at its first
failure, so most of these were never reached in an unpatched build). Fixed:

- `shell/features.h`: Stage passes the retained **PERFORM** page over (the
  docs' hub plan and the tests keep B2 at ARP, CHORD, MIDI FX), and ARP2 is
  Full's alone.
- `shell/stage_map.h`: the landing after a passed-over page kept the ternary
  in its comment — PANEL (and now PERFORM) land forward, the rest backward.
- `shell/bindings.cpp`: PRESETS shows the plug-in's three performance macros
  whatever its panel (the docs' words); a kit's Stage **FX** edits the last
  pad's chain, not the track's (`stage_fx_chain`, as its drawing and undo did).
- `tests/rhythmer.cpp` and the palette names (NIGHT is RHYTHMER's now), the
  Scenes and Song menus (GEN, ARRANGE), the kit's B1 (SOUND precedes TRIM).

The stock profile and the project file are untouched: an old project plays as
it did, and the stock app's pages keep theirs.

## Testing

`tests/test_rhythmer_relaxed.py` runs the shell test suite with GCC 15's two
new warnings relaxed (`requires` as a field name, the fortified `memmove`
false positive); the repo's own `test_rhythmer.py` keeps its flags.

```sh
python3 -m unittest tests.test_rhythmer_relaxed -v   # in runtime/, ~2 min
```

## Build for the hardware and install

Two ways to get an ARM64 binary (the device runs Linux ARM64):

**GitHub Actions (no local toolchain).** Push this branch with the included
`.github/workflows/build.yml` to a GitHub fork — the free arm64 runner builds
it and hands back `rhythmer-arm64.tar.gz` with `sample-base` and its hash.
The first run may want a package name or a dependency path adjusted (see
`docs/BUILD-0.5.0.md` and `runtime/base/tools/Dockerfile`).

**Docker on the machine.** Install Docker Desktop, then from the repo root:

```sh
docker build -t rhythmer-builder -f runtime/tools/plugin_support/Dockerfile runtime
docker run --rm --platform linux/arm64 -v "$PWD":/source -w /source/runtime \
  rhythmer-builder sh -ec 'make -j2 RHYTHMER_VERSION=0.5.0 build/rhythmer'
```

Install on the card (the full 0.5.0 SD ZIP first, this binary in its place):

1. **Back up the whole card** on a computer (projects and samples live on it).
2. Install the official [0.5.0 SD ZIP](https://github.com/jazzyrhythmer/mpc-sample-rhythmer-os/releases/download/v0.5.0/RHYTHMER-OS-0.5.0-SD.zip)
   per `docs/SD_CARD_GUIDE.md` (1.4 firmware: Developer Mode on, then
   `autorun.sh` + `autorun/` + `Rhythmer/` to the card's top level).
3. Replace `autorun/rhythmer/sample-base` with the built binary.
4. Update its line in `autorun/rhythmer/SHA256SUMS` (the boot checks it):
   `sha256sum sample-base` → replace the hash before `  sample-base`.
5. Eject safely, insert, power on, accept the autorun prompt. The wheel's
   push returns to the stock app; a reboot boots stock first.

## On the device

After the mod's build runs, walk this list (a project with a plug-in or MIDI
track, the external synth playing):

1. **ARP layout**: select the track, **B2** → **ARP** — **K1** walks the six
   modes (…, **Walk** last), **K2** turns the arpeggiator on and off, **K3**
   latches **HOLD** — no Shift. **SHIFT** + K1–K3: gate, rate, octaves.
2. **Walk**: hold three keys — the run steps one note up or down and turns at
   its ends; release one key and the walk keeps going over the rest.
3. **ARP2**: **B2** again — **K1** **PROB** from 100 down; at 70 the run
   thins out, at 0 it is silent, back at 100 it is whole. Every step's shape
   keeps its order.
4. **Arp to notes**: on the same track **SEQ → B1 CLIPS → SHIFT + B3** (or the
   page's own) — the written notes carry the chance; open the pattern after
   and each note's chance shows on Step Edit.
5. **Nothing else moved**: the kit's pads, the mixer, the input's aux
   processing (the GRIND chain), saving and reopening a project.
