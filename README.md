# Late Again: Funniest One-Line Excuse

Entry for the make.fun bounty
[Late Again: Funniest One-Line Excuse](https://make.fun/c/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c)
— one line, under 160 characters, the funniest possible excuse for turning
up late to work.

## The line

```
I was locked out by my own smart lock. It recognised my face, decided I looked too tired to work, and refused to open.
```

## How it works

`main.py` (Python 3, standard library only, deterministic) writes the line
to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) and
self-checks on every run: 1–1000 characters, under 160 characters, a single
line, not only whitespace, no trailing whitespace, and byte-identical on a
read-back round trip. It exits non-zero if any check fails.

Run it locally:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/lateagain-out python3 main.py
```

## Files

- `main.py` — the entry program
- `README.md` — this file
- `BUILD_LOG.md` — build log
- `LICENSE` — MIT
- `.makefun/owner.json` — payout wallet
