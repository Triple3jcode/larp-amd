# AMD RX 6000 (RDNA 2) crash on death / damage: fix and workaround

> **Two options.**
> 1. **Fix (in this branch's code):** the crashing shader keeps running. On RDNA 2 its heap
>    indices are marked non-uniform. Confirmed on an RX 6800 (and the same fix in wizardslop
>    0.2.0 was confirmed on an RX 6650 XT and an RX 6900 XT). A complete ready-to-run package
>    is on the [releases page](https://github.com/Triple3jcode/larp-amd/releases/tag/v2026.12.06-rdna2-fix),
>    or build `larp.exe` from this branch yourself.
> 2. **Workaround (any larp-amd build):** skip the shader with
>    `LARP_LEAVE_OUT=3e28ebd6128bd351`. Works with iceboerg's own releases, but the shader's
>    work is lost (nothing visible was noticed).
>
> The code here is iceboerg's `v2026.12.05-amd-rdna2-test3` plus one small change (see below).

## The problem

On AMD Radeon RX 6000 cards (RDNA 2; seen on RX 6800 and RX 6700 XT) larp crashes with
**`exit -2005270523` (`0x887A0005`, GPU device removed / page fault)** when damage or death
effects play, for example:

- the player dies or is nearly dead ("Wasted", the screen going dark at low health),
- hitting an NPC or a wall with a car,
- killing or injuring NPCs, blood effects,
- some cutscenes and missions where the player gets hurt.

It is timing-dependent: the same action sometimes passes and sometimes crashes.

## Cause

The crashing program is the compute shader **`3e28ebd6128bd351`** (projected decals: blood,
damage). It picks a texture slot **per lane**: the code chooses "this slot, or slot 0"
separately for each lane (`v_cndmask`) before it samples.

For a different RDNA 2 crash, larp-amd test3 reads every heap index that is not marked
non-uniform **once for the whole wave** (`heap_first_lane`, `WaveReadLaneFirst`). For this
shader that is wrong: the whole wave then uses the *first lane's* slot, which for the other
lanes is a slot not meant for them. Its descriptor points at memory that is not mapped, and the
GPU page-faults. That happens only when the shader has work to do, which is during damage and
death effects.

## Option 1: the fix (this branch)

`crates/larp-shader/src/emit/lower.rs` (`heap_nonuniform_for`) and `shader.rs` (`heap_handle`):
on an RDNA 2 host the heap indices of `3e28ebd6128bd351` are marked **non-uniform**, so each
lane gets its own descriptor and the first-lane read leaves this program alone. Every other
program and every other card is translated exactly as before.

- On by default on RDNA 2 hosts (the same detection `heap_first_lane` uses).
- `LARP_HEAP_NONUNIFORM=0` turns it off; `LARP_HEAP_NONUNIFORM=<hash>,<hash>` marks exactly
  the listed programs instead (for testing other shaders).
- The switch is part of the translation cache key. The first start after updating re-translates
  the shaders, which takes a while.

The idea comes from wizard369op's
[wizardslop 0.2.0](https://github.com/wizard369op/wizardslop/releases/tag/larpslop-0.2.0)
(GPL-3.0-or-later), which does the same for this program.

**Tested on an RX 6800 (16 GB, Ryzen 9 5900X)** with the shader running and no `LARP_LEAVE_OUT`:
player death, car hits on NPCs and shooting all play through without a crash (~18 fps, as
before). That test used a local build with the same change behind a switch; the release build
of this branch (fix on by default) was then played as well, again without a crash.

Build: see the README / `docs/faq.md` ("building from source"), then replace `Larp\bin\larp.exe`.
Do **not** also set `LARP_LEAVE_OUT=3e28ebd6128bd351`, or the shader is skipped anyway.

## Option 2: the workaround (any build)

Skip the shader with larp's existing switch:

```
LARP_LEAVE_OUT=3e28ebd6128bd351
```

**Where to set it: in `Larp\bin\launch.ps1`.** `series-x.cmd` / `series-s.cmd` start the game
through `launch.ps1`, and that script **removes every `LARP_*` variable from the environment**
before it starts `larp.exe`. Setting the variable in your own PowerShell window or in a `.cmd`
file therefore does nothing. (Thanks to a community tester for finding this.)

1. Open `Larp\bin\launch.ps1` in Notepad (make a backup first).
2. Find the line that clears the variables (Ctrl+F: `env:LARP_*`):
   ```powershell
   Get-ChildItem env:LARP_* | ForEach-Object { Remove-Item "env:$($_.Name)" }
   ```
3. Add this line **directly below it** (not above, or it is removed again):
   ```powershell
   $env:LARP_LEAVE_OUT = '3e28ebd6128bd351'
   ```
4. Save and start the game as usual with `series-x.cmd` / `series-s.cmd`.

**Check that it is active:** the larp log of that run must mention `3e28ebd6128bd351` in a
"left out" line (`named in LARP_LEAVE_OUT`). If it doesn't, the variable did not reach larp.

This is an environment variable, **not** an `options.ini` setting. If you already use
`LARP_LEAVE_OUT` for other hashes, add it with a comma: `cad3ecfdcdcf2a7d,3e28ebd6128bd351`.

With the workaround on an RX 6800: player death, kills, blood and car crashes worked, and a
15-minute session ran without a crash. Skipping the shader leaves its output buffer at old
values, so nothing visibly breaks.

## How it was found

- Radeon GPU Detective crash captures (RX 6800) named the faulting compute dispatch and the
  `image_sample_lz` after a `v_cndmask` + `v_readfirstlane` index chain.
- A community RX 6700 XT tester matched it to larp's hash `3e28ebd6128bd351` (`LARP_SHADER_SAVE`).
- Dead ends, for the record: relay off, `LARP_RT_WHOLE`, re-sending descriptor heap pages,
  and a texture-type guard on the slot. All still crashed.
- wizard369op found that marking the indices non-uniform fixes it. We reproduced that on the RX 6800.

## Credits

- **iceboerg**: larp-amd, the AMD port all of this is built on, including the RDNA 2 work in test3.
- **larp / VIctory**: their original authors.
- **Triple3jcode** (RX 6800): the crash analysis. Radeon GPU Detective captures that pinned the
  crash to this compute shader and its fault chain, the `LARP_LEAVE_OUT` workaround confirmed
  first, the `launch.ps1` pitfall documented, and the fix verified with the shader running.
- A community **RX 6700 XT tester**: matched the shader's larp hash.
- **wizard369op** (wizardslop 0.2.0): the non-uniform fix idea.

All code is iceboerg's larp-amd (based on larp / VIctory), see `LICENSE`.
