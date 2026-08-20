---
# sqz-oomz
title: Emit §ref handles for dropped segments
status: todo
type: feature
created_at: 2026-08-20T20:34:26Z
updated_at: 2026-08-20T20:34:26Z
---

Durable fix behind the sqz-bcst decision. Lossy post transforms (entropy truncation, token pruning) are now strictly opt-in (--mode aggressive or preset post_transforms.enabled=true) because a dropped segment has no recovery handle. If omission emitted a `§ref:HASH§` for each dropped segment — same contract as dedup, resolvable via `sqz expand` — it would be recoverable, and could then earn its way back into default mode.

- [ ] Store dropped segment content in the dedup cache at truncation time (`sqz_engine/src/entropy_truncator.rs:157-176`)
- [ ] Replace `[N low-information segments omitted]` with per-segment `§ref:HASH§` markers
- [ ] `sqz expand` resolves them like any dedup ref
- [ ] Revisit whether ref-backed omission can re-enter default mode (update sqz-bcst decision record if so)
