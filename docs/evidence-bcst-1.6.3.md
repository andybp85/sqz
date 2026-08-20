# Evidence for `sqz-bcst`, measured on 1.6.3

Not a new issue — `sqz-bcst` already lists all of this. This is post-fix data it does not have yet, taken from a
build of `andybp85/sqz` at `9acc1a8` running as the real Claude Code hook on macOS 26.5 arm64.

## `sqz-m1ui` is confirmed fixed

The fixture from the 2026-08-20 report round-trips in safe mode. Same file, same build:

| mode | tokens | lines with no surviving trace | `[N … omitted]` |
| --- | --- | --- | --- |
| `safe` | 5291/5291 (0%) | 0 | no |
| `default` | 4436/5291 (16%) | 10 | yes |
| `auto` | 4436/5291 (16%) | 10 | yes |

Input is `~/.claude/README.md`, 340 lines. "No surviving trace" is conservative: a line counts only when *none* of
its distinctive words appear anywhere in the output, so n-gram (`«A1»`) and `§dict§` substitution are excluded — those
are recoverable and are not the complaint. Two earlier candidates were thrown out this way, `settings.json`
(252 lines, all recoverable substitution) and `awake.py` (0% reduction, pure abbreviation).

## Bullet 1 — the hook path cannot reach safe, by construction

`sqz hook claude` given a Bash tool call returns:

```sh
sed -n 1,40p README.md 2>&1 | sqz compress --cmd 'sed -n 1,40p README.md'
```

No `--mode`. And `sqz hook <TOOL>` takes no options at all — `-h` is its only flag — so this is not something an
operator can configure from `settings.json`. Whatever preset the hook path should use has to be decided in
`sqz/src/main.rs:2387`.

Note that `--mode default` omits exactly as much as `auto` (table above). `9acc1a8` gated
`compression.post_transforms` off for the safe preset only, so the branch the hook actually lands in is unchanged.
Fixing this by routing the hook to safe would work; leaving `default` lossy and relying on the router would not.

## Bullet 2 — the verifier does not fire on segment loss

Direct answer to "investigate why segment loss passes verification": on the runs above that dropped 10 lines, there
is **no verifier banner at all**. Full stderr of the `auto` run that omitted:

```text
[sqz] adaptive: high session pressure (312888 tokens/30min), escalating compression
[sqz] 4436/5291 tokens (16% reduction) [cat]
[sqz] n-gram abbreviation: 21 tokens saved
```

`--mode default` on the same input prints only the token line, and also omits. So
`engine.rs:156`'s confidence check is not merely scoring the loss too generously — it is not reached, or scores
above threshold, on inputs where whole sections vanish. Whatever the verifier measures, it does not measure this.

## Non-determinism worth knowing before anyone tries to reproduce

`sqz/src/cli_proxy.rs:331` escalates on session pressure, and the number moves between invocations — 294407, then
298336, then 312888 tokens/30min across three runs in one session. Same command, same file, different pressure. A
user report of "it dropped my content" will often not reproduce on a quiet session.

## Source pointers

| What | Where |
| --- | --- |
| The transform that deletes lines | `sqz_engine/src/entropy_truncator.rs:157-176` |
| Preset gate added by `9acc1a8` | `sqz_engine/src/preset.rs` (`compression.post_transforms`), applied in `pipeline.rs` |
| Agent hook subcommand | `sqz/src/main.rs:2387` (`sqz hook <tool>`) |
| Router: Safe / Default / Aggressive | `sqz_engine/src/confidence_router.rs:29` — there is no `Auto` variant; CLI `auto` means "let the router pick" |
| Verifier fallback | `sqz_engine/src/engine.rs:156` |
| Session-pressure escalation | `sqz/src/cli_proxy.rs:331` |

## Reproduction

Nineteen lines of README-shaped markdown. `safe` keeps all of it; `default` and `auto` drop five:

```text
3:## Setting up a new machine
6:    ```bash
7:    python3 -m venv ~/.claude/python    # any Python >= 3.13
8:    ```
10:1. Point every repository on the machine at the hook dispatcher:
```

A heading, a numbered step, and **the whole fenced code block — opener, command, closer**. The reader is left with
"Build the Python venv:" followed by nothing. That is the shape of the failure that matters for an agent: not
degraded prose, but a removed instruction that leaves valid-looking markdown behind.

```bash
cd "$(mktemp -d)"
printf '%s\n' \
  '- Session state (`projects/`, `history.jsonl`) is large, and the harness rewrites it constantly.' \
  '- `python/` is the shared skills venv. Its pinned lock lives in `skills/managing-python-env/requirements.txt`.' \
  '- `skills/` is a separate repository at <https://github.com/andybp85/ai-skills>.' \
  '- `platform.md` and `settings.local.json` hold machine-local or private values.' \
  '' \
  '`plans/` is also untracked: plan mode writes it with generated filenames, and those plans usually describe other' \
  'repositories. Authored plans for this one go in `docs/plans/`.' \
  '' \
  '## Setting up a new machine' \
  '' \
  '1. Clone this repository to `~/.claude`.' \
  '1. Clone the skills repository into `~/.claude/skills`.' \
  '1. Build the Python venv:' \
  '' \
  '    ```bash' \
  '    python3 -m venv ~/.claude/python    # any Python >= 3.13' \
  '    ```' \
  '' \
  '1. Point every repository on the machine at the hook dispatcher:' > small.txt

sqz compress --mode safe    --cmd sed < small.txt > safe.out
sqz compress --mode default --cmd sed < small.txt > default.out
diff <(grep -vxFf safe.out small.txt) <(grep -vxFf default.out small.txt)
```

## Bullet 3 is already done downstream

The `SQZ_NO_DEDUP=1` wording is corrected in this machine's `~/CLAUDE.md`: it now says the variable suppresses
`§ref:` emission only and is not a way to get byte-exact output. The tracked copy in the sqz repo still needs it.
