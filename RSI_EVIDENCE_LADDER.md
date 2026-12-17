# RSI evidence ladder (directive levels 0–5)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

**Fixed 17 December 2026, before any final run of IMPROVER-2 or SELFMOD-1 and before any of their scores existed.** The commit that adds this file is the freeze. A later change is allowed only as a dated, labelled amendment, and never after a relevant score exists.

This is not a second ladder. It maps the RSI proof mission's six levels onto the public 8-level ladder (`cain42-project-genesis-omega` @ `51f21fa`, `QUALIFICATION_LADDER.md`) and uses its definitions of order:

- `Q1(E)`: skill at improving solvers;
- `Q2(E)`: skill at improving improvers;
- same start `s0`/`E0`, same budget, fresh tasks.

It is our own ladder, not a scientific standard.

## Rules for every level

1. **Plan first.** A plan is public with pass marks, the primary test, seeds from a future randomness round, and total-compute accounting (search, evaluation, failed candidates, retries, meta-steps, successor building) before the final run.
2. **Two scorers.** A second, separately written scorer reaches the same verdict from the raw rows. Each locks a hash of its output before either is opened. If they disagree, no level is awarded.
3. **Unseen tasks.** Unseen means checked by function **and** behaviour against every development and earlier held-out task, not by ID.
4. **One verifier pass.** The standalone verifier passes on the published package: integrity, lineage, completeness, numbers. Integrity is reported apart from science.
5. **No credit for cheaper explanations.** Arms that must fail to explain the gain:
   - frozen parent;
   - random modification;
   - extra search at equal total compute;
   - memory only;
   - hand-designed mechanism;
   - best static architecture;
   - shuffled or random prior.

   A gain that one of these explains is credited to that cause, not to self-modification.
6. **Near misses** (point estimate past the mark but bound not, or the reverse) are reported as NOT MET with the numbers, never rounded up.

## The levels

| Level (directive) | Maps to (8-level ladder) | Acceptance (all needed) | Fails if | Standing 17 Dec |
|---|---|---|---|---|
| **0: Capability improvement** | 1 | The improver's product beats the frozen solver on unseen tasks at equal total compute, learning included. One-sided 95% bound > 0 and gain ≥ the planned minimum | Gain vanishes at equal compute or on unseen tasks | **Met in constructed worlds** (CIE-1 T1/T3, SEQREC-1). Not across unrelated tasks |
| **1: Improver improvement** | 5, with the "self-improved" condition | (a) `Q1(E1) > Q1(E0)` from the same start and budget on practised **and** sealed kinds; (b) **self-caused:** the self-modified `E1` beats an improver that the frozen `E0` edited for the same rounds (S4-type test); (c) beats random modification and extra compute; (d) the change is executable code or algorithm in the improver, recorded as a diff | (b) fails → "improver got better, not self-caused" (IMPROVER-1's standing). Gain from ordering, memory, a larger pool or a hand design → credited there | **Not met.** (a) met once (IMPROVER-1 S1/S2); (b) failed (S4) |
| **2: Inventor improvement** | 2 with 5 | Level 1, where the modified component is the invention or discovery machinery (candidate generation, primitive or operator invention, search-space construction), and the successor finds more **new, useful** parts on unseen tasks than the frozen inventor and than random modification, at equal compute | More proposals without more verified inventions. A reordered fixed space (INF-1 type) | **Not met** (CIE-1 T12 −7.4; INF-1 is reordering only) |
| **3: Generational recursion** | 6 | G0→G1→G2(→G3). Each step meets Level 1 against **its own frozen parent**, built by the parent's machinery. **Plus** `Q2(G1) > Q2(G0)` (third order: better at improving improvers). **Plus** the chain beats the original given the whole chain's compute | Any step fails → the chain stops there and is reported as bounded. G3 not better → no "sustained compounding" | **Not met** (IMPROVER-1 P1 missed; LINEAGE-1/2/3, PRS-1, RGN-1 failed) |
| **4: Generalization** | 6 + 8 (transfer part) | Level 3 gains hold on task **families** never used in development (function- and behaviour-checked), on a changed primitive set, and in at least one environment not built by us | Gain disappears outside the development families | **Not met** (transfer within family only) |
| **5: Independent replication** | 7 (outside half) | An unaffiliated party re-runs the central result from the published protocol, artifacts and verifier, with their own run, and reports the same verdict | Only internal re-scoring, or a review without a re-run | **Not met for any RSI result.** Existing outside verification: Darla Brown reproduced the frozen KSR-81R engine (14/14 main checks); Amanda did a signed, paid offline review. Neither covers an RSI result |

## How the running studies will be read

- **IMPROVER-2** (C++ substrate, self-directed edits against equal non-self edits): primary is Level 1(b). Level 1 is awarded only if (a)–(d) all pass with both scorers.
- **SELFMOD-1** (the improver rewrites its own executable search strategy): Levels 1 and 2. Unseen tasks are the sealed set: tasks sha256 `8924336760e72510dc66b1bd516de04742dd393781910ecc8a81b84a17e5f9a1`, labels sha256 `d13114f7799aae135af015b5ef5677129a88ffe8146d420ef63a90332414d171`, revealed only after both scorers lock.
- **GENESIS-INF-1** (learned search-order prior): at most Level 0 and "improver state improved". **Never Level 1 or above under this ladder**, whatever its numbers.
- **The opencode app's C++ swap folder** (`project-genesis-v3-2026-12-17/`): no level until a Claude session checks it and it is re-run under a public plan.

## What we knew when writing this

- IMPROVER-1 (published) met level 5 of the 8-level ladder without the self-caused condition.
- IMPROVER-2 development: no new program yet beats the hand design as a maker of improvers.
- The opencode diagnostic: the zero-gain parent P0 gives a flat meta-objective.
- INF-1 results did not exist when this was written.
- Claude, an AI agent, wrote these criteria.
