# Hand-porting Demon's Souls fixes from the USA lift to the Asia lift (BCAS-20071)

Context: this is the Demon's Souls PS3 static recompilation port (the brief the Asia hand ports were made with;
the tree names below are the working copies used then). The game's PPU code is lifted to C++
(`recompiled/ppu_recomp_NNN.cpp`, one `void func_XXXXXXXX(ppu_context* ctx)` per guest function, named by guest address;
labels `loc_XXXXXXXX`). Our fixes live in `patches/lifted-code.patch`, a diff against the USA (BLUS-30443) lift.
The Asia disc is an EARLIER build of the game (Jan 2009 vs the US late 2009): ~45% of functions are byte-identical,
most others are the same source with moved addresses, different TOC/struct offsets, sometimes changed logic.

Trees (all lifts of the same lifter; do not re-lift):
- `port_us/`    US lift, UNPATCHED.            `port_us_p/` US lift WITH lifted-code.patch applied (what the fix looks like).
- `port/`       Asia lift, UNPATCHED (read only).
- `port_asia_p/` Asia lift with every hunk the porter could carry over already applied. YOU EDIT HERE, only in the
  files your task names. Other agents edit other files at the same time: never touch a file you were not given.
- `port_*/game/EBOOT.ELF` the decrypted executables (US / Asia), big-endian PPC64 ELF.

What is left (the porter's rejects): `scratch_asia/try7.patch.rejects` — each `### <US file>:<US old line>: why` block is a
hunk of the US patch (with ' ', '-', '+' lines against the US lift). Your task lists the ones that are yours.

Tools (python, run from the worktree root, use `python -I`):
- `scratch_asia/fdiff.py port_us func_US port func_ASIA [regex]` — line-by-line differences of two lifted functions.
- `scratch_asia/fmatch.py port_us port ..\ds_regions\us2asia.json func_US ...` — finds Asia counterparts by text.
  Results already found are in `scratch_asia/funcs_asia.json` (exact = same code once numbers are blanked; fuzzy = score).
- `tools/us2eu_map.py tr ..\ds_regions\us2asia.json 0xADDR` — US->Asia address map (only where it is certain; it refuses
  interiors of changed functions and much data). Python: `import us2eu_map; m = us2eu_map.load(path); m.tr(a)`.
- `scratch_asia/find_data.py port_us/game/EBOOT.ELF port/game/EBOOT.ELF 0xADDR` — search US data bytes in Asia.
- Known address pairs (US -> Asia): TOC bases 0x019B5040->0x01A01CA8, 0x019D3BAC->0x01A20814, 0x019C448C->0x01A110F4;
  the game's frame-step float 0x018C8DB4 -> 0x0190A710 (found through the main loop's TOC anchor: US func_0001B8D0
  reads TOC slot -0x7F84(r2) then -0x7F78 off it; Asia func_00019718 reads -0x7F88(r2) then -0x7F70). Data addresses are
  best found that way: find code that uses the address in US, its Asia counterpart, and follow the same loads there.

Rules for a port:
1. Every guest address in added code (func_/loc_/0xXXXXXXXX, ctx->lr = return addresses) must be the Asia one. Struct
   field offsets (e.g. +0x2D4 on the character) and TOC offsets must be checked against the Asia code: an earlier build
   can have different layouts. Verify each by reading the Asia code that touches the same field, not by assuming.
2. Keep the edit's behaviour the same as the US fix; keep the comments (they cite NOTES fix numbers); add a short
   `/* Asia: ... */` note where something differs (an offset, a changed function shape).
3. If a fix cannot be ported safely (the code it hooks does not exist in Asia, or you cannot be sure of an address),
   do NOT guess: leave a compiling no-op (or the feature disabled, with its symbols still defined if other code calls
   them) and say so in your report.
4. Lifted control flow: hooks inserted mid-function must sit at the same point in the guest instruction stream as in
   US (match by the instructions around it). `ctx->lr = 0x...` values are the guest return address after the call.
5. Do not run builds or the game. You may compile-check nothing; just be careful with C++ syntax (the files are huge,
   edit with exact string replacement).

Report back (final message, concise): per hunk — ported / ported with changes (what) / not ported (why); every address
and offset you chose with the evidence (one line each); anything you are unsure of.
