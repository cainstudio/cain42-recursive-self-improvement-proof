# BASELINE AUDIT: starting point of the RSI proof mission

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

External verification: Amanda (signed paid offline review, 165 checks across 100 repositories) · Darla Brown (signed reproduction of the frozen KSR-81R engine, 14 of 14 main checks). Every study below other than KSR-81R is an **internal study**.

Written 17 December 2026, 14:10–14:30 UTC, by one Claude session (Genesis ∞, b08152). **Remote state was read from GitHub at 14:0x UTC, not from local copies.** The head commit of each of the 94 RSI-related repositories is in [`BASELINE_REMOTE_HEADS.tsv`](BASELINE_REMOTE_HEADS.tsv). Nothing was changed, stopped or overwritten.

## 1. What each line actually shows

"Self-caused" means that the improver's own edits, and not a cheaper explanation, were shown to be the reason for the gain.

| Line | Repository @ commit | Verdict as published | What it actually shows |
|---|---|---|---|
| RSI-SO-2 (12 Dec) | `cain-42-meta-evolution-2026-12-12` @ `0c8f275` | SUPPORTED (P1 +0.2318) | All 20 contrasts recompute exactly (standalone verifier). **The whole gain sits on 3 "held-out" tasks that run the same function as development tasks** (code and behaviour). 2 of the 3 "inventions" were already expressible in the frozen vocabulary. The hand-written families are a search shortcut. Cross-family transfer is **not shown**. |
| RSI-SO-3 (12 Dec) | same @ `0c8f275` | NOT SUPPORTED | Adaptive trigger adds nothing. Fixed triggers differ by ≤ 0.015, so there was nothing to select. |
| RSI-SO-4F | same | SUPPORTED | Successor-improver advantage present from generation 1. Within-run gain ≈ 0. |
| **Second, different "RSI-SO-2/3"** | `cain42-meta-evolution-rsi-so2-so3` @ `1d1c1d4` | SO-2 +0.0403, SO-3 +0.0104, both "PARTIALLY SUPPORTED" | **Name conflict.** A different campaign with the same names. It must always be cited by repository, never by name alone. |
| HDA-1 / Stream V2 | `cain42-hda1-stream-v2-rsi-evidence` | SECOND_ORDER_RSI_PARTIALLY_SUPPORTED | Its own factorial shows the effect is carried by human-designed mechanisms. Stream V2's +0.1500 learned from and was scored on **the same 30 tasks**. The "+0.0778 cold-start transfer" is RSI-SO-1, not transfer. The package cannot run on its own (KSR-81R files missing). |
| RSI-HO-5 / HO-6 / HO-7 | in `cain-42-meta-evolution-2026-12-12` | HO-6 NOT SUPPORTED. HO-7 PARTIALLY SUPPORTED, "LEVEL5_BEATS_LEVEL4" | **Conflict to keep visible:** the 17 Dec re-check found HO-5's Level 5 identical to Level 4 on all 24 seeds. HO-7 is a different study. Neither shows a higher-order effect over a matched non-recursive control. |
| PRS-1 (pure RSI genesis) | `cain-prs-pure-rsi` @ `e1a8049` | NOT SUPPORTED (census RSIE-d4f3e65b) | Failed: the improvement procedure did not improve at producing improvements. |
| KSR-20 (governed RSI) | `cain-ksr20-governed-rsi` @ `dd5761a` | PASS, census class SUPPORTING, level L1 | Ordinary (first-order) improvement under governance. Not improver improvement. |
| RGN-1 | census RSIE-cc1ff6a6 | NOT SUPPORTED | A self-learned improver-of-improvers did not beat its controls. |
| **RGN-2** | preregistered 11 Dec (census `RGN2_PREREGISTRATION.json`, RFC 3161). Code `/root/cain-work/lineage2/src/cain/rgn2` | **No result** | **Not running** (no process or service on 17 Dec). Preregistered, never finished. Left untouched. |
| RGN-3 | census `RGN3_DEVELOPMENT.json` | development pilots only | Not preregistered. Raises no level. |
| RSI census (11 Dec) | `cain-42-rsi-evidence-2026-12-09` @ `c1f5d33` | 452 studies classified | No study classified as verified RSI. 4 partially verified (E172, IOP-2, SOP-3, SOP-6). 92 failed. 23 blocked or never finished. |
| LINEAGE-1/2/3 | `cain42-rsi-lineage{1,2,3}-*` | NOT SUPPORTED / C_COMPUTE / NO_EFFECT | Inherited lineages did not beat compute or restart controls. |
| V12 / V13 / MERT-3 / SCI-1 / SEQREC-1 / CIE-1 | HQ `evolution/effects.json` | mixed, 49 tested effects (23 supported, 22 not, 4 exploratory) | Learning from own finds helps in some worlds (SEQREC-1, ONJOB-1, CIE-1 T1/T3). Second-order gains do not compound across rounds. |
| **IMPROVER-1** (17 Dec) | `cain42-improver-1-self-improvement-test` @ `e3a298f`; independent scores `cain42-project-genesis-omega` @ `0257e88` | C1, S1, S2 supported. P1, P2, S3–S6 not | **The strongest result to date.** An evolved improver is better at improving solvers (second order, two scorers agree), **but self-editing was not the cause** (S4 not supported: the original's edits did as well), and it is not better at improving improvers (P1 +0.9992 against a mark of 1.0). Level 5 met, not credited to self-editing. Level 6 not met. |
| Genesis ∞ / GENESIS-INF-1 | `CAIN-42-PROJECT-GENESIS-INFINITY` | INF-1 **running** (seed round 6736165 passed 13:59:30 UTC) | INF-1's "improver" is a **learned search-order prior** over a fixed search space. **Under this directive that cannot count as self-modification** (Part II excludes reordering a fixed search space). It can support at most capability (Level 0) and "the improver's state got better", never Level 1+. |
| C++ swap test ("V3/V4") | `CAIN-42-PROJECT-GENESIS-INFINITY` main @ `eaee3b6`, folder `project-genesis-v3-2026-12-17/`; branch `project-genesis-infinity-20261217` @ `96d947b` | "null + blocker" | **Written and pushed by the opencode app, not by a Claude session. Unchecked, not preregistered by hash. The single-pusher rule was bypassed.** Its finding agrees with IMPROVER-2 development: the frozen parent P0 has zero solver gain, so "improve the improver" is flat at its start (the substrate problem in Part III). Its pages print a zero external-replication counter, which conflicts with the project's verification wording. |

## 2. Answers to Part I.4

| Question | Answer | Best evidence |
|---|---|---|
| Measurable capability improvement? | **Yes**, many first-order results at equal compute, in constructed worlds | CIE-1 T1/T3, SEQREC-1, ONJOB-1, KSR-20 |
| Measurable improvement to an improver? | **Yes, once, second order:** IMPROVER-1 S1 and S2 (two scorers) | IMPROVER-1 |
| Transfer? | **Within family only.** Across families: not shown | SO-2 re-check, ATOM_TRANSFER_FAIL, CIE-1 T11 |
| Genuine self-modification as the cause? | **No.** IMPROVER-1 S4 not supported. Every other "self-improvement" is reordering, inheritance, or selection from human-designed options | IMPROVER-1, HDA-1 factorial, SO-2 |
| Generational improvement of the improver? | **No.** P1 missed. LINEAGE-1/2/3, PRS-1, RGN-1 failed. V12 levels off after generation 3 | as listed |
| Running now | GENESIS-INF-1 (unit `genesis-inf1b`). SO-2 code re-execution (paused for INF-1). ROUNDS-1 and IMPROVER-2 development (paused for INF-1). The opencode app is running 3 processes of its own | `systemctl`, 14:0x UTC |
| Blocked or inconclusive | RGN-2 (never finished). IMPROVER-2 (no frozen plan yet). C++ swap (flat parent). Model fine-tuning (no GPU, awaits budget) | as listed |

## 3. Conflicts reconciled

1. **Two studies named RSI-SO-2/3.** Both stay. Cite them by repository and commit. Neither shows cross-family transfer.
2. **"Level 5 beats Level 4" (HO-7) and "L5 == L4" (HO-5 re-check)** are different studies. Both stay visible.
3. **SO-2 "held-out transfer".** The original contamination audit compared task IDs only. The function-level check shows 3 development twins. The original evidence is unchanged and the correction is additive (Genesis ∞, `verifier/reports/so2.txt`).
4. **INF-1 held-out set.** It was read by the opencode app's own script (`/root/cain-work/improver-swap-test-20261217/swap_run.py`) from a copy. INF-1's frozen files still match their hashes, and its learning used the curriculum only. INF-1 is unaffected, but **those 12 tasks are no longer unseen** for any later study. SELFMOD-1 uses a new sealed set (commitment `selfmod/SEALED_HELDOUT_COMMITMENT.md`, Genesis ∞ `d2dbc78`).
5. **The opencode app** wrote files into the IMPROVER-2 folder (flagged there by the campaign session) and pushed `eaee3b6` and `96d947b`. Nothing it produced counts as evidence until a Claude session checks it and it is labelled as such. Removing those commits needs a force-push: **user decision**, not taken.

## 4. What the next experiment must beat

- **Same start, same budget**, against the frozen parent, random modification, extra compute, memory only, a hand-designed mechanism, the best static architecture, and a shuffled prior.
- **Self-caused:** the self-modified improver must beat an improver that the *original* edited for the same number of rounds (IMPROVER-1's S4 failed exactly here).
- **Non-degenerate parent:** before any final run, show that the original improver improves the solver (gain > 0 with a CI) and that at least one hand-made edit to the improver improves that gain. IMPROVER-1's development (S1 +5.6) and the opencode diagnostic (I0 beats P0, HAND beats I0) show that such a gradient exists **when the parent is not P0 = zero gain**.
- **Unseen tasks checked by function and behaviour**, not by ID.
