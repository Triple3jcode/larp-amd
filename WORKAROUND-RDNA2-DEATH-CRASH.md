# AMD RX 6000 (RDNA 2) crash on death / damage — WORKAROUND, not a fix

> **This branch contains a workaround, not a fix.** The code here is iceboerg's
> `v2026.12.05-amd-rdna2-test3` **unchanged**. This branch only adds this note
> (and a line at the top of the README). The workaround switches one GPU shader off; the real bug is still there.

## The problem

On AMD Radeon RX 6000 cards (RDNA 2; seen on RX 6800 and RX 6700 XT) larp crashes with
**`exit -2005270523` (`0x887A0005`, GPU device removed / page fault)** when damage or death
effects play, for example:

- the player dies or is nearly dead ("Wasted", the screen going dark at low health),
- hitting an NPC or a wall with a car,
- killing or injuring NPCs, blood effects,
- some cutscenes and missions where the player gets hurt.

It is timing-dependent: the same action sometimes passes and sometimes crashes.

## The workaround

Skip the compute shader **`3e28ebd6128bd351`** with larp's existing switch:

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
If you start `larp.exe` directly (not through `launch.ps1`), setting it in the same PowerShell
window first is enough.

### Results on an RX 6800 (16 GB, Ryzen 9 5900X)

- Before: every player death crashed instantly; car impacts and kills crashed often.
- With the workaround: player death ("Wasted") plays through; killing and injuring NPCs, blood
  and car crashes work; a 15-minute session in the world ran without a crash.
- Performance unchanged (~17–19 fps average in that test, same as before).
- Nothing obviously missing on screen.

## What is known about the shader

Found with Radeon GPU Detective (two crash captures) and larp's `LARP_SHADER_SAVE`:

- DXIL hash `b818455565b02003ac4b6d3a80763305`, larp hash `3e28ebd6128bd351`.
- A small compute pass (1–30 thread groups per dispatch). It reads many constants and some
  textures and writes per-item values into a buffer, most likely part of the damage/hit
  effects. When it is skipped that buffer keeps its previous contents, which is why nothing
  visibly breaks.
- The fault: the shader reads a texture index from a constant buffer (one value for the
  whole wave, clamped to the title's view slots), loads the descriptor from that view heap
  slot and samples it. The descriptor in that slot points at memory that is not mapped, so
  the GPU page-faults. A second capture showed buffer descriptors of the same dispatch faulting too.

Ruled out on the RX 6800 (each tested separately, crash stayed):
relay off, `LARP_RT_WHOLE`, reading heap indices for the first lane only, skipping 31 other
candidate shaders, and re-sending descriptor heap pages before each submission.

## Toward a real fix (not done here)

The likely mechanism is that the slot it samples sometimes holds a different kind of view (for
example a buffer view) or a stale one. On the console the hardware reads those bytes as a
texture descriptor and gets harmless junk from memory the game owns. On the PC the slot holds a real
D3D12 descriptor whose bytes, read as an image on RDNA 2, point to an unmapped address.
RDNA 3/4 cards use a different descriptor layout and do not seem to crash.

A proper fix would let the shader run but make it check whether the slot really holds a
texture view (for example a per-slot bit the host keeps), and read a null texture otherwise.
This has been suggested to the larp-amd maintainer; this branch does not attempt it.

## Credits

The larp hash was matched by a community RX 6700 XT tester; the crash captures and analysis
were done on an RX 6800. All code is iceboerg's larp-amd (based on larp / VIctory); see
`LICENSE`.
