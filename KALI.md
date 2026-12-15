# KALI: a dark-psy fork of RhinoTiger for the M-VAVE FM-1

Fork of hacha's RhinoTiger (GPL-3.0-only), built on fm1-base and felucca-bsp. All RhinoTiger controls are unchanged.

## What is new

- **Boot picture**: the Kali cover (tools/kali-boot.gif, made into app/kali.h by `python3 tools/kali.py`), pulsing with the tempo.
- **EVOLVE** (FX, pressed again after ECHO): moves the macros by itself over the bars.
  K1 RATE (OFF, 8, 16, 32, 64, 128 bars) / K2 DEPTH / K3 SHAPE (SWAY, RISE, FALL, WALK, SURGE) / K4 AIM (DARK, ENERGY, DETAIL, DRIFT, DARK+DRIFT, ALL).
- **FLOW** (FX, pressed a third time): what the sections do to the macros.
  K1 BREAK DARK (a break and its build get darker) / K2 BUILD RISE (energy climbs through a build) /
  K3 DROP BLAST (a blast after the drop, fading over 4 bars) / K4 CREEP (dark creeps up over each 32 bars).
  Everything starts at OFF/0, so the sound is RhinoTiger's until you turn them. FX once more returns to ECHO; GLO is GLOBAL as before.
- **Four dark worlds** after CHROME SWARM (turn PRESETS): DARK FOREST 150, ACID TRIBE 172, NIGHT SHIFT 136, IRON RITUAL 176.
  AUTO PLAY still draws from the first eight only.
- Package identity: name KALI, id_prefix FM-1_9301 (app/fm1.toml). Saved RhinoTiger settings are read and carried over.

## Build

    ./build.sh --host      # simulator (gcc + Pillow)
    ./test.sh evolve       # the new test
    ./build.sh             # device package app/build/kali.fwsc (JieLi toolchain + AC79 SDK, see README.md)

Or push to GitHub and tag `v1.0`: .github/workflows/release.yml builds the .fwsc.
`base/` already holds fm1-base with felucca-bsp in base/bsp (no submodule step needed).

## Status

Tested in the host simulator only (not compiled with the JieLi compiler, not run on a device).
Four older tests (fx, kit, line-new, phase-build) fail the same way on the unmodified RhinoTiger source in the test sandbox.
Back up the FM-1 first; hold REC while powering on for the rescue mode.
