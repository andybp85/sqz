---
# sqz-5ayo
title: Verifier never fires on segment loss
status: completed
type: bug
priority: normal
created_at: 2026-08-20T20:15:13Z
updated_at: 2026-08-20T21:10:41Z
---

Split from sqz-bcst checkbox 2, settled by post-fix evidence in docs/evidence-bcst-1.6.3.md (measured on 1.6.3 at 9acc1a8).

Not a scoring problem: on runs where `default`/`auto` dropped 10 lines of ~/.claude/README.md, stderr shows **no verifier banner at all**. Either `engine.rs:156` is unreached on the post-transform path, or it scores inputs with whole vanished sections above threshold. Whatever the verifier measures, it does not measure segment loss.

Independent of the sqz-bcst design decision: even if omission is gated out of the hook/default path, `aggressive` still omits, so the verifier must catch it regardless.

- [x] Regression test first: `verify_flags_whole_segment_loss` (plus intact/truncation/diff tolerance tests) — watched fail, then green
- [x] Traced: verify WAS reached — segment loss tripped at most one of seven averaged checks (6/7 = 0.86 > 0.6 threshold), so no fallback and no banner
- [x] Fix: whole-segment-loss sentinel (run of >=2 lost lines, or one lost line >=25 chars; JSON/diff exempt) caps confidence at 0.5. Split API: verify_lossless (default/auto/safe) vs verify (aggressive/formatters, where elision is intended)
- [x] Testability: moot — pressure escalation was removed from the hook path in 96b82eb, so pressure no longer selects modes and repros are deterministic

## Summary of Changes

Added a whole-segment-loss sentinel to the verifier: contiguous input lines with no surviving trace (first-40-chars probe; short/blank/ANSI lines neutral; JSON and diffs exempt) cap confidence at 0.5, forcing safe-mode fallback. Scoped via a split API — `Verifier::verify_lossless` on the paths that promise losslessness (default, auto, safe), tolerant `Verifier::verify` for aggressive mode and formatter output. Four new tests, each watched fail first.
