---
# sqz-bcst
title: Decide whether segment omission belongs in the claude hook path at all
status: completed
type: task
priority: normal
created_at: 2026-08-20T19:08:01Z
updated_at: 2026-08-20T21:10:41Z
---

Follow-ups from the 2026-08-20 safe-mode report (items 3-4 and related observations), after the safe-mode fix in sqz-m1ui:

- [x] Decide whether entropy truncation / token pruning belong in default mode for the Bash hook — decided: they do not. Lossy post transforms are now strictly opt-in: unset preset key = disabled, default/auto never run them, explicit --mode aggressive (or preset post_transforms.enabled=true) does. Hook-path pressure escalation to aggressive removed from cli_proxy. Ref-emission for dropped segments split to a follow-up feature bean.
- [x] Verifier did not flag the dropped segments in default mode — investigated: no verifier banner fires at all on segment loss. Split into bug sqz-5ayo.
- [x] CLAUDE.md escape-hatch claim is wrong: SQZ_NO_DEDUP=1 only disables §ref§ emission, it does not give uncompressed output. Fixed: ~/CLAUDE.md corrected downstream; repo CLAUDE.md corrected in this commit.
- [x] Byte thresholds documented on the `compression.post_transforms` preset field (preset.rs): JSON projection >100 (JSON), RLE >200, sliding-window >300, entropy truncation >500, token pruning >100 prose. Config knobs deferred — YAGNI until someone needs to tune them.

## Evidence (2026-08-20, measured on 1.6.3 at 9acc1a8)

Full post-fix measurements in `docs/evidence-bcst-1.6.3.md`. Key findings for the remaining decision (checkbox 1):

- The hook path cannot reach safe by construction: `sqz hook <TOOL>` takes no options and emits no `--mode`; the preset is decided in `sqz/src/main.rs:2387`. Not operator-configurable from settings.json.
- `--mode default` omits exactly as much as `auto` — 9acc1a8 gated `compression.post_transforms` off for safe only, so the hook branch is unchanged. Routing hook to safe would work; relying on the router would not.
- Failure shape on the 19-line repro: default drops a heading, a numbered step, and a whole fenced code block (opener, command, closer), leaving valid-looking markdown with a removed instruction.
- Safe gave 0% reduction on the fixture; n-gram saved only 21 of the ~855 tokens default saved — most of default savings on prose is the omission itself.
- Session pressure (`cli_proxy.rs:331`) escalates non-deterministically between runs; user reports may not reproduce on quiet sessions.

## Decision record (2026-08-20)

Segment omission does NOT belong in the hook path, nor in default/auto mode anywhere: a dropped segment has no `sqz expand` handle, and the hook consumer cannot opt in or out. Implemented:

- `pipeline.rs`: unset `compression.post_transforms` now means disabled (was: enabled) — lossy is opt-in.
- `Preset::default()`: post_transforms unset.
- `engine.rs`: new `compress_aggressive()` forces post_transforms on (respecting an explicit preset opt-out); `--mode aggressive` is the only lossy entry point. Auto routing never enables lossy.
- `cli_proxy.rs`: removed session-pressure escalation to aggressive (the hook path lost content non-deterministically under load; pressure metric stays in the store, unused for mode selection).

Verified: evidence repro now byte-identical (md5 match) in default and auto; aggressive still compresses lossily. 1281 workspace tests pass (5 new: pipeline None-semantics, engine default/auto/aggressive mode contract, hook-under-pressure). Ref-emission for dropped segments is the follow-up feature that could earn omission back into default.

## Summary of Changes

All four items resolved across three commits: lossy transforms made strictly opt-in with the hook path never escalating (96b82eb), verifier segment-loss sentinel + ref-backed omission (this commit), CLAUDE.md wording and evidence import (26840e8). Follow-ups sqz-5ayo and sqz-oomz both completed.
