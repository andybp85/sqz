---
# sqz-oomz
title: Emit §ref handles for dropped segments
status: completed
type: feature
priority: normal
created_at: 2026-08-20T20:34:26Z
updated_at: 2026-08-20T21:10:41Z
---

Durable fix behind the sqz-bcst decision. Lossy post transforms (entropy truncation, token pruning) are now strictly opt-in (--mode aggressive or preset post_transforms.enabled=true) because a dropped segment has no recovery handle. If omission emitted a `§ref:HASH§` for each dropped segment — same contract as dedup, resolvable via `sqz expand` — it would be recoverable, and could then earn its way back into default mode.

- [x] Store dropped segment content: truncator returns `dropped_segments` (sha256 + text); engine persists each via `cache_manager.store_compressed` on every path it owns (compress + compress_aggressive)
- [x] Replaced: inline per-segment `§ref:HASH§` markers at the segment position, output rebuilt in input order
- [x] `sqz expand` resolves them — verified live: aggressive dropped 3 segments, `sqz expand cf2c4a77dddfbd51` returned the heading byte-exact
- [x] Revisited — not yet: token pruning (same post_transforms gate) still removes words with no handle, and ref markers degrade inline reading flow. Default stays lossless; revisit after real-world use of aggressive-with-refs.

## Summary of Changes

Entropy truncation now emits an inline `§ref:HASH§` (sha256 of segment, 16-char prefix) per dropped segment instead of a trailing count marker; `EntropyTruncResult.dropped_segments` and `CompressedContent.dropped_segments` carry the content out, and the engine stores each in the dedup cache so `sqz expand` recovers it. Best-effort store failures warn about the dangling ref. Three new tests plus the engine-level round-trip, each watched fail first. Default mode remains lossless — see checkbox 4.
