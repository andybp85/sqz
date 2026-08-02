# Case Study: Compression Failure Modes in a Real Debugging Session

Field report from an agent debugging session (2026-07-23) in a SwiftUI mixer-control app, where sqz handled all initial code
exploration. The bug under investigation: meter levels missing for higher channel numbers, caused by a hardcoded
`values.prefix(12)` in a meter-row view. 7 sqz calls total.

## Tally

| # | Call | Outcome |
|---|------|---------|
| 1 | `sqz_list_dir` project root | ✅ fine |
| 2 | `sqz_grep "16"` in a package dir | ✅ fine (noisy but complete) |
| 3 | `sqz_grep "channel"` in the app dir | ✅ fine — surfaced the "first 12 channels rendered" comment |
| 4 | `sqz_read_file` on a meters view | ✅ fine (3 segments elided, none needed) |
| 5 | `sqz_read_file` on the buggy view | ⚠️ recoverable miss |
| 6 | `sqz_grep "prefix\|0..<1\|..<12\|..<16"` in the view's dir | ❌ silent false negative |
| 7 | `sqz_read_file` on a layout helper | ✅ fine |

## The recoverable miss (#5)

The compressed read kept the comment `// first 12 channels rendered` but elided the body containing the actual bug line
(`values.prefix(12)`) inside "6 low-information segments omitted." Cost: one raw read fallback.

Acceptable failure mode: the omission is *visible* — the reader knows segments were dropped and can escalate. Escape
hatch worked as designed.

## The dangerous miss (#6)

`sqz_grep` pattern `prefix|0..<1|..<12|..<16` over the directory containing the bug returned **0 matches** — while
`prefix(12)` sat in a file in scope, and a plain read found it immediately after.

Cause: the pattern was treated as a **literal string, not alternation regex**. Regex mode is opt-in via `regex: true`;
without the flag the whole pattern is one literal substring. The empty result returned `§ref:e3b0c44298fc1c14§` — the
empty-content hash — so the 0-match was even dedup-cached.

Why this is the bad kind: nothing signals content was dropped. A 0-match reads as "the code doesn't exist." A less
suspicious pass would have concluded there was no channel cap and kept hunting elsewhere.

## Working rules adopted during the session

- `sqz_grep`: one plain literal term per call; no alternation or regex metacharacters unless passing `regex: true`.
- Treat any 0-match on a metacharacter-bearing pattern as suspect → re-run with a native grep.
- Compressed reads that elide segments near the area of interest → raw-read the file before drawing conclusions.

## Resolution

Fixed in the sqz repo (see CHANGELOG, Unreleased): when `regex` is false and the pattern contains regex
metacharacters, `sqz_grep` now appends a loud note to the output header stating the search was literal and naming the
`regex: true` escape hatch. The silent case is gone; the first working rule above still stands as good hygiene.

Session ratio: 2/7 calls dropped needed content; 1 was self-announcing, 1 was silent. Reads degrade safely; grep was
the risk surface.
