---
# sqz-7xa3
title: 'sqz_grep: warn when metacharacter pattern searched as literal'
status: completed
type: bug
priority: normal
created_at: 2026-08-02T18:47:42Z
updated_at: 2026-08-02T18:53:57Z
---

Prior-session finding: sqz_grep pattern 'prefix|0..<1|..<12|..<16' returned 0 matches silently because regex mode is opt-in (regex: true, default false) and the caller assumed auto-detection. Silent false negative — 0-match reads as 'code doesn't exist', and empty output dedup-caches to the empty-content hash.

Fix (agreed with Andy): when regex is false and the pattern contains regex metacharacters, append a loud note to the sqz_grep output header telling the caller the search was LITERAL and to pass regex: true for regex mode. Non-breaking; also makes 0-match output non-empty so the empty-hash §ref§ artifact disappears for this case.

- [x] Failing test: metachar pattern without regex flag → output contains literal-search warning note
- [x] Implement warning in handle_sqz_grep (sqz-mcp/src/lib.rs)
- [x] All sqz-mcp tests pass (38/38; full workspace 1274 passed, 0 failed)
- [x] Update docs (CHANGELOG Unreleased entry; schema already documented literal default; README does not describe sqz_grep match behavior)

## Summary of Changes

- `sqz-mcp/src/lib.rs`: added `has_regex_metachars()` (excludes `.` — dotted literals are common and self-matching under regex) and appended a note line to the `sqz_grep` output header when `regex` is false and the pattern bears metacharacters: `note: pattern contains regex metacharacters but was searched as a LITERAL substring; pass regex: true for regex mode`. Warning fires regardless of match count, so partial literal matches on an intended-regex pattern also self-announce. Output is never empty for this case, killing the empty-hash §ref§ dedup artifact.
- Tests: `test_sqz_grep_warns_when_metachar_pattern_searched_literally` (regression, written first, seen red) and `test_sqz_grep_no_warning_for_plain_literal_or_regex_mode`.
- `CHANGELOG.md`: Unreleased → Fixed entry.
- Verified in Docker (`rust:latest`, no local toolchain): workspace 1274 passed, 0 failed.
