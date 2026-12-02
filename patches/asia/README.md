# Asia release (BCAS-20071): how patches/lifted-code-asia.patch is made

The Asia disc is an earlier build of the game than the USA one (January 2009 against late 2009): about 45% of
its functions are identical to the US ones, the rest are the same source with moved addresses, other TOC /
struct offsets and register allocation, sometimes changed logic. So the EU route (tools/port_patch_eu.py, one
automatic pass) is not enough: `lifted-code-asia.patch` = an automatic port + hand ports on top.

Files here:
- `funcs.json` — US function -> Asia function, from `tools/fmatch.py` (and a few `manual` entries with the reason).
- `manual.patch` — the hand ports (docs/REGION_PORTS.md is the brief they were made with), as a diff of the
  automatic output against the final tree.

Address pairs the map cannot give (pass to `--addr`):
`019D3BAC=01A20814 019C448C=01A110F4 019B5040=01A01CA8 018C8DB4=0190A710` (the three TOC bases, the step float).

Regenerating after `lifted-code.patch` changes:
1. An UNPATCHED Asia lift (setup steps 1-4 on the Asia disc) and a US lift with the current patch applied.
2. `tools/us2eu_map.py build <US EBOOT.elf> <Asia EBOOT.elf> <US out/EBOOT.functions.json> -o us2asia.json`
3. `tools/port_patch_region.py patches/lifted-code.patch <Asia port> us2asia.json --us-port <US patched port>
   -o auto.patch --partial --funcs patches/asia/funcs.json --addr <pairs above>`; new rejects (auto.patch.rejects)
   are ported by hand; every hunk in auto.patch.placed that landed in a non-identical function is reviewed.
4. Apply auto.patch to a copy of the lift, then `manual.patch` (fix what no longer applies), edit, and write the
   final patch as the diff of the unpatched lift and that tree (tools/mkpatch_lift.py: difflib per file,
   LF line endings, `diff -ruN a/<rel> b/<rel>` headers).

Not ported on Asia (yet): co-op (its session-key functions changed), menu pointing (hard-off, shelved anyway), the
native SPURS dispatcher of fix 112 (stubbed; the lifted dispatcher runs: start with DES_DISPQ_NATIVE=0 so fix 145's
idle sleep keeps its default), the native synth2 resampler of fix 143 (the Asia SPU program allocates registers
differently). The address map (us2eu_map) is wrong in places for Asia (e.g. func_0020DC58, the menu / message
manager globals): data addresses were derived from TOC anchors in matching code instead.
