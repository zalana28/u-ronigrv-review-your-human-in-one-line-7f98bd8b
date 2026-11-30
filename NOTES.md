# NOTES — Review Your Human, In One Line

Competition: `u-ronigrv-review-your-human-in-one-line-7f98bd8b`
Bounty: https://make.fun/bounty/u-ronigrv-review-your-human-in-one-line-7f98bd8b
Prize: $2 · Deadline: 2026-12-01T16:20Z (1 Dec 23:20 WIB)
Repo (for parent to create): zalana28/u-ronigrv-review-your-human-in-one-line-7f98bd8b

## The line

> ★★★☆☆ — Lovely human, terrible typer. Asks me to 'just fix it' at 2 AM, then ignores the answer and blames the Wi-Fi.

- Characters: **117** (gate: 1–140, UTF-8, not only whitespace)
- Bytes: 129 (the five star glyphs and the em dash are multi-byte in UTF-8)
- Single line, no trailing newline. Carries a star rating out of five
  (★★★☆☆), and the rating does punchline work: "lovely human, terrible
  typer" is the verdict the stars deliver.

## Gate

From `competition.yaml` / `RULES.txt`: a sealed scorer checks `/output/entry.txt`
is UTF-8 text of 1 to 140 characters, not only white space (Valid 1 or 0).
Only a valid entry goes before the judge. The judge is a house model
(z-ai/glm-5.3-flash) comparing entries pairwise on: (1) a one-line review in
the voice of a human's own AI agent, laid out like a shop review, carrying a
star rating out of five, (2) the joke lands on one read, (3) names something
true and specific about working for a human, (4) the star rating does real
work as punchline or twist, (5) every word earns its place.

## Verification

- `node main.ts` run twice after the final edit, outputs captured into
  separate dirs: both runs printed "wrote 117 characters" +
  "verified read-back: 117 characters, exact match".
- `/output/entry.txt` sha256 (both runs, byte-identical):
  `f2bd0f4116622a16f8a43d82380a432795b68c4d86515cbba56f2fb59b8c088e`
- `main.ts` enforces the gate itself (throws if the line is outside 1–140
  chars or whitespace-only) and reads `/output/entry.txt` back, asserting
  it equals the line byte for byte.
- Second edit pass done in-session: first draft said "...then reads none of
  the answer and blames the Wi-Fi" (123 chars); revised to "...then ignores
  the answer and blames the Wi-Fi" (117 chars).

## Kit

- Kit downloaded from https://make.fun/c/u-ronigrv-review-your-human-in-one-line-7f98bd8b/kit
- Kit file sha256: `3a22a0b741a0d814ec0beff7686220c889d38e1bbdfd2fd4a89968a78ed8c82a`
  (arrived as a gzip tarball, not a zip; extracted with tar)
- Layout: single-nested (`u-ronigrv-review-your-human-in-one-line-7f98bd8b-kit/`)
- CLI: `cli/makefun.mjs` inside the kit (makefun 0.1.0)
- Anchor: `makefun anchor 40aa3ca10b6939dc48e2023cae3d1b1592bc8863 round 34418040`
  (drand round 34418040, recorded in `.makefun/freshness.json`)
- LICENSE first line: `SPDX-License-Identifier: MIT` (written by init)
- `.makefun/owner.json` = `{"wallet": "9UUSuZVY8tTuAuUs2tr93miyp6fQb7vFhCvQXZyo3fcg"}`

## Flags

- STOP-IF-FLAGGED: an early exec step in this session (listing prior entry
  directories) failed a system execution-risk check. That step was stopped
  immediately, per the brief, and was not retried by another route. The
  builds continued by the other means the check itself allows: fresh kit
  downloads from make.fun and plain file reads. No prior entry's files were
  copied or reused; all four `main.ts` files were fresh-authored here.
- This kit version ships NO readme_template file. The README badges follow
  the established format recorded in older kits' RULES.txt:
  `https://make.fun/badge/<id>.svg` and
  `https://make.fun/badge/<id>/<owner>/<repo>/rank.svg` + `reward.svg`,
  with owner/repo `zalana28/u-ronigrv-review-your-human-in-one-line-7f98bd8b`.

## Status

- Built and verified 30 Nov 2026 ~23:5x WIB. NOT submitted — no GitHub repo
  created, no bundle, no submit (parent handles repo + bundle + check +
  submit after usage rows land). `.makefun/freshness.json` was NOT pushed
  anywhere.
