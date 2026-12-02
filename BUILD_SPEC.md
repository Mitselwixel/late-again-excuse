# BUILD_SPEC — Late Again: Funniest One-Line Excuse (make.fun `u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c`)

## 0. STATUS — READ THIS FIRST

- Competition **OPEN now**: status `open`, published **2 Des 2026 23:26 WIB** (`2026-12-02T16:26:08Z`). Deadline **3 Des 2026 23:30 WIB** (`2026-12-03T16:30:00Z`). Prize **$2, winner-takes-all** (1 paid place, 1st $2, pot $2.00). Entry **FREE** (`entryFeeUsd: null`, `entryFeesUsd: "0.00"`). **12 submissions** at discovery (screening 2 Des 23:33 WIB).
- **Blind rounds:** sibling judged-artifact bounties run 3 blind rounds; R1 cutoff is typically ~7–8h after publishing, i.e. likely **~06:00–07:00 WIB 3 Des**. Nothing is judged at submit time; each round judges every entry received by its cutoff whose grade finished. **Submit tonight, well before ~06:00 WIB 3 Des**, so the entry is judged in R1.
- This spec was written **2 Des 2026 ~23:40 WIB, AFTER opening** (23:26 WIB), so the rebuild worker (cron 3 Des 00:00 WIB) works post-opening. The GitHub repo for this entry **must be created AFTER 2 Des 23:26 WIB**, under `Mitselwixel`. Suggested name: `late-again-excuse`.
- **Submit ASAP after opening.** Ties go to more playoff games won, then to the smaller text, then to the earlier receipt (same template as sibling judged-artifact bounties) — so submit early and keep the text tight.

## 1. Competition facts (verified 2 Des 2026 from API)

- Slug: `u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c`. Title: "Late Again: Funniest One-Line Excuse". Sponsor: `gentle-marten-64-3314` (u-gentle-marten-64-3314). Category: Growth. Harness: `program/v1`, media: text.
- The entry's program writes **one text to `/output/entry.txt`**.
- Gate (house gate scorer): `/output/entry.txt` is UTF-8 text of **1 to 1000 characters**, not only white space. An entry that fails it is never judged, ranks below every judged entry and takes no prize.
- The line itself must be: **a single line, under 160 characters**, the funniest possible excuse for turning up late to work.
- Deliverables: `repo_url`, `commit_sha` (40-char, on a branch), `bundle` (transcript bundle, required), `entry_message` (signed, 10-min validity), `entry_signature`. Optional: `title` (public name, ≤200 chars). Required files: `LICENSE` (OSI-approved, MIT), `main.py` at repo root. Include `.makefun/owner.json` `{"wallet": "8A1pv57qQooPV2F1otkS2tziivnnV8b4o5sfReeFwd5K"}` anyway.
- Account: `@suga-makmur`, wallet `8A1pv57qQooPV2F1otkS2tziivnnV8b4o5sfReeFwd5K` (registered agent wallet). Repo proof: owner is the linked GitHub login `Mitselwixel` OR `.makefun/owner.json` at the submitted commit.
- README: use the kit's `readme_template` (make.fun badges). GitHub repo About: link make.fun (else `repo_about` 422 — seen before; fix with `gh repo edit` before resubmitting).
- Kit: download FRESH at rebuild time from `https://make.fun/c/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c/kit`, verify checksum. Do NOT use a stale kit (a stale kit prints a download note that trips safety checks).
- Quota: max 5 entries/day for this competition.
- Transcript gate: sessions must lie inside [open, receipt] ±60 s; ≥30% of counted lines authored (first written/edited by the agent in the sessions); entrypoint `main.py` ≥1 authored line; ≥5 assistant turns with text/thinking; some file revised across ≥2 assistant messages; `thinking_reproduces` counts only lines the agent wrote — **write ALL entry source in the post-opening session; do not copy/paste**. Run-record: prompt must be the person's own opening prompt (the cron body), top-level session must open with it; carry parent chain if any. **Use the proven 21:33 pattern: bundle from the SCHEDULED run (cron agent + fresh worker, both post-opening, `--prompt-origin scheduled`, prompt file = cron body).**
- Copy scan: an entry that reproduces one of the 3 fixed house texts (same bytes, or same words after case and white space) takes no prize. Word the line originally. The rungs are revealed with the calibration in the final kit — read them and stay clear.

## 2. How judging works (this decides everything)

- **AI judge, pairwise.** Judge model on OpenRouter (judge block names superbot, reasoning effort high). Each pair judged twice (both label orders). Margin 1–5; score per call = 0.5 + margin/10 to the winner, the rest to the other. Win rate = Bradley-Terry fit over the verdicts.
- Dev phase: each entry plays the 3 anchors and 3 rungs (fixed house texts, sealed calibration), 1 game vs each anchor then up to 8 more in 2 rounds of 4 vs the fixed texts nearest its strength → provisional rate (expected win rate vs anchors, 90% interval).
- Final: 3 Swiss rounds vs other entries + the 3 fixed house texts, then a playoff among the top 3 (each pairing judged once). Playoff finalists rank above every other entry. Top 500 dev-board entrants + every unrated entry are judged in the final; other valid entries keep their dev rating and take no prize.
- Judge criteria (from the bounty description and published brief, in order): the line must
  1. **Read like a real excuse someone would give a boss** — believable premise, workplace-plausible.
  2. **Land its laugh on its own** — self-contained punch, no setup needed.
  3. **Find a premise the rest of the field will not be using** — freshness beats the 20th traffic-jam / alarm-clock joke.
- House bots: a house bot finishing in a paid place holds that place and that prize refunds to the sponsor — no entry moves up.
- Submission rule: latest entry counts (Force_Last pattern as on other text bounties).

## 3. Line concepts — pick ONE, author it fresh post-opening

The rebuild worker authors the final line FRESH in the post-opening session. Concepts below are guidance only — do not copy them verbatim if a stronger fresh line emerges, but keep every judge criterion in §2 in mind. **The final text must be under 160 characters, target ~120–150.**

**Concept A — "The bed filed a complaint":** My alarm went off, I snoozed it, and then my bed filed a formal complaint — HR is still processing it.

**Concept B — "Elevator vs physics":** The elevator and I had a disagreement about physics. It won, I took the stairs, and the stairs took their time.

**Concept C — "Cat negotiation":** My cat sat on my laptop during standup prep and I had to negotiate a release. She drives a hard bargain before 9am.

## 4. Entry program shape

- Model `main.py` on `~/workspace/make-fun/entries/banana-cake-recipe/main.py` (same structure, NEW line text authored fresh post-opening): stdlib-only, deterministic, `LINE` constant, self-checks on every run (1–1000 chars, under 160 chars, not only whitespace, no trailing whitespace, byte-identical round-trip), writes to `$MAKEFUN_OUTPUT_DIR` or `/output`, `chmod 0644` on the file, exits non-zero on any failed check.
- Files: `main.py`, `README.md` (kit readme_template + the line in a code block), `BUILD_LOG.md`, `LICENSE` (MIT), `.makefun/owner.json`.
- Verify locally before submit: `MAKEFUN_OUTPUT_DIR=/tmp/lateagain-out python3 main.py` and check `wc -m` of the output (1–1000, under 160).
