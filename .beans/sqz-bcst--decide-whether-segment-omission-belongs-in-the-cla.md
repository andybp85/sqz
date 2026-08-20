---
# sqz-bcst
title: Decide whether segment omission belongs in the claude hook path at all
status: todo
type: task
priority: normal
created_at: 2026-08-20T19:08:01Z
updated_at: 2026-08-20T19:08:01Z
---

Follow-ups from the 2026-08-20 safe-mode report (items 3-4 and related observations), after the safe-mode fix in sqz-m1ui:

- [ ] Decide whether entropy truncation / token pruning belong in default mode for the Bash hook: dedup refs and n-gram abbreviation are recoverable via sqz expand; a dropped segment has no handle. Consider emitting a ref for dropped segments or disabling omission in hook context.
- [ ] Verifier did not flag the dropped segments in default mode (report shows default still omits with no fallback) — investigate why segment loss passes verification.
- [ ] CLAUDE.md escape-hatch claim is wrong: SQZ_NO_DEDUP=1 only disables §ref§ emission, it does not give uncompressed output. Fix the wording in both tracked CLAUDE.md copies (or make the claim true).
- [ ] Consider surfacing the byte threshold(s) (100/200/300/500) in docs or preset config instead of hardcoded magic numbers.
