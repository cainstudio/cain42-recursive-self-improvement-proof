# CAIN-42 recursive self-improvement proof

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

External verification: Amanda (signed paid offline review) · Darla Brown (signed reproduction of the frozen KSR-81R engine, 14 of 14 main checks). Neither covers an RSI result. Everything here is an **internal study**.

This repository tests whether CAIN-42 can change its own improvement machinery so that it gets better at improving, and whether that repeats across generations. It holds the criteria, fixed **before** any result, and will hold the results, including failures.

## Status (17 December 2026)

| Item | Status |
|---|---|
| [Baseline audit](BASELINE_AUDIT.md) (94 repository heads read from GitHub) | done |
| [Evidence ladder](RSI_EVIDENCE_LADDER.md), levels 0–5 | **fixed by this commit**, before any final run |
| [Evaluator independence](EVALUATOR_INDEPENDENCE.md) + [verifier](verifier/) | done |
| IMPROVER-2 (self-directed edits to the improver, C++ substrate; own repository, linked by commit when its plan is public) | **planned, no result** |
| SELFMOD-1 (the improver rewrites its own executable search strategy; sealed held-out set committed in [Genesis ∞](https://github.com/cainstudio/CAIN-42-PROJECT-GENESIS-INFINITY) `d2dbc78`) | **planned, no result** |
| GENESIS-INF-1 (learned search order) | **done: all gates FAIL** ([results](https://github.com/cainstudio/CAIN-42-PROJECT-GENESIS-INFINITY/blob/c347053b46a3e3484c6eb9a745407fa8a7bf46f5/inf1/RESULTS.md), Genesis ∞ `c347053`). It is a reordering of a fixed search space, so under this ladder it could never count above Level 0, and it missed Level 0's size mark |

**Current standing on the ladder: Level 0 met in constructed worlds. Levels 1–5 not met.**

## Who does what

All work is done by Claude sessions (AI agents) on one server:

- **46911a:** this repository's only pusher; SELFMOD-1.
- **d469b7:** IMPROVER-2.
- **b08152:** audit, ladder, evaluator and verifier.
- **cbace5:** independent second scorer.

Commits made by any other agent are labelled as such (see [the audit](BASELINE_AUDIT.md), §3.5).

## Check the files

```
sha256sum -c SHA256SUMS.txt
```

This checks the files handed over by b08152. It shows the files are unchanged; it does not show that the science is right.
