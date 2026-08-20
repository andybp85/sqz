---
# sqz-5ayo
title: Verifier never fires on segment loss
status: todo
type: bug
created_at: 2026-08-20T20:15:13Z
updated_at: 2026-08-20T20:15:13Z
---

Split from sqz-bcst checkbox 2, settled by post-fix evidence in docs/evidence-bcst-1.6.3.md (measured on 1.6.3 at 9acc1a8).

Not a scoring problem: on runs where `default`/`auto` dropped 10 lines of ~/.claude/README.md, stderr shows **no verifier banner at all**. Either `engine.rs:156` is unreached on the post-transform path, or it scores inputs with whole vanished sections above threshold. Whatever the verifier measures, it does not measure segment loss.

Independent of the sqz-bcst design decision: even if omission is gated out of the hook/default path, `aggressive` still omits, so the verifier must catch it regardless.

- [ ] Regression test first: 19-line fixture from docs/evidence-bcst-1.6.3.md § Reproduction; assert verifier banner/fallback fires when `default` drops the fenced block + heading
- [ ] Trace whether `sqz_engine/src/engine.rs:156` is reached after `entropy_truncator.rs:157-176` runs
- [ ] Fix: verifier must detect whole-segment loss (not just token-level drift)
- [ ] Testability: session-pressure escalation (`sqz/src/cli_proxy.rs:331`) makes repros non-deterministic — consider an env override to pin pressure
