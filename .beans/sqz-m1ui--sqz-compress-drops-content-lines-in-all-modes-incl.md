---
# sqz-m1ui
title: sqz compress drops content lines in all modes including safe
status: completed
type: bug
priority: normal
created_at: 2026-08-20T18:58:40Z
updated_at: 2026-08-20T19:07:51Z
---

Report from ~/Desktop/sqz-drops-content-2026-08-20.md: sqz compress deletes whole non-low-information lines (headings, numbered steps, paragraphs) and replaces them with '[N low-information segments omitted]'. --mode safe (documented 'preserve everything') drops the same lines; its banner and the omission marker contradict each other in one output. Trigger appears size-based (threshold between 87 and 257 tokens). SQZ_NO_DEDUP=1 does not prevent it.

- [x] Reproduce with the byte-exact fixture from the report
- [x] Find code path emitting the omitted marker; determine why safe mode reaches it
- [x] Failing test first
- [x] Fix root cause
- [x] Verify repro passes, test suite green

## Summary of Changes

Root cause: `CompressionPipeline::compress` runs a post-stage block (json_projection, RLE, sliding-window dedup, entropy truncation, token pruning) gated only on content length, never on the preset. `compress_safe` builds a stages-only safe preset, so the block ran anyway; non-JSON input over 500 **bytes** (the report guessed a token threshold; it is `content.raw.len() > 500`) lost segments irrecoverably.

Fix: new `compression.post_transforms` preset key (`Option<PostTransformsConfig>`, serde default None = enabled, so existing preset files and default mode are unchanged). The safe preset sets `enabled: false`; all five post-stage transforms are gated on it. Covers `--mode safe`, the confidence-router safe route, and the verifier low-confidence fallback.

Tests: `test_compress_with_mode_safe_preserves_all_lines` (engine, red before fix) and `compress_post_transforms_disabled_preserves_long_text` (pipeline). Workspace suite 1276 passed. CLI repro from the report now returns the 1002-byte fixture byte-identical at 0% reduction with no omitted marker.
