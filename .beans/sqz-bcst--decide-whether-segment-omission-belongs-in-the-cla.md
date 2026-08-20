---
# sqz-bcst
title: Decide whether segment omission belongs in the claude hook path at all
status: todo
type: task
priority: normal
created_at: 2026-08-20T19:08:01Z
updated_at: 2026-08-20T20:15:27Z
---

Follow-ups from the 2026-08-20 safe-mode report (items 3-4 and related observations), after the safe-mode fix in sqz-m1ui:

- [ ] Decide whether entropy truncation / token pruning belong in default mode for the Bash hook: dedup refs and n-gram abbreviation are recoverable via sqz expand; a dropped segment has no handle. Consider emitting a ref for dropped segments or disabling omission in hook context.
- [x] Verifier did not flag the dropped segments in default mode — investigated: no verifier banner fires at all on segment loss. Split into bug sqz-5ayo.
- [x] CLAUDE.md escape-hatch claim is wrong: SQZ_NO_DEDUP=1 only disables §ref§ emission, it does not give uncompressed output. Fixed: ~/CLAUDE.md corrected downstream; repo CLAUDE.md corrected in this commit.
- [ ] Consider surfacing the byte threshold(s) (100/200/300/500) in docs or preset config instead of hardcoded magic numbers.

## Evidence (2026-08-20, measured on 1.6.3 at 9acc1a8)

Full post-fix measurements in `docs/evidence-bcst-1.6.3.md`. Key findings for the remaining decision (checkbox 1):

- The hook path cannot reach safe by construction: `sqz hook <TOOL>` takes no options and emits no `--mode`; the preset is decided in `sqz/src/main.rs:2387`. Not operator-configurable from settings.json.
- `--mode default` omits exactly as much as `auto` — 9acc1a8 gated `compression.post_transforms` off for safe only, so the hook branch is unchanged. Routing hook to safe would work; relying on the router would not.
- Failure shape on the 19-line repro: default drops a heading, a numbered step, and a whole fenced code block (opener, command, closer), leaving valid-looking markdown with a removed instruction.
- Safe gave 0% reduction on the fixture; n-gram saved only 21 of the ~855 tokens default saved — most of default savings on prose is the omission itself.
- Session pressure (`cli_proxy.rs:331`) escalates non-deterministically between runs; user reports may not reproduce on quiet sessions.
