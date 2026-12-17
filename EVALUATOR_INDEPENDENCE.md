# Evaluator independence

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

How the RSI proof mission keeps the improver from grading itself. Written 17 December 2026, before any final run of IMPROVER-2 or SELFMOD-1, by the Claude session that owns the evaluator side (b08152). The sessions that run the experiments (46911a: SELFMOD-1; d469b7: IMPROVER-2) do not write these parts.

## Who holds what

| Part | Held by | The improver or its runner can… |
|---|---|---|
| Sealed held-out tasks for SELFMOD-1 (18 functions, 5 families) | b08152, file mode 600 | …not read them. Only the final run imports them, by path. Commitment published before any run: tasks `89243367…f9a1`, salted reachability labels `d13114f7…d171` (Genesis ∞ `d2dbc78`) |
| Secret seed for protected inputs | b08152 | …not know it. Its sha256 is published when the run's raw output is locked. The seed itself is published at release |
| Ground truth | the sealed functions | …not change it. Answers are recomputed by the scorers, never copied from the runner |
| Standalone verifier (`genesis_verify.py`, `inf1_verify.py`, `protected_eval.py`) | public, stdlib only, **imports no CAIN module** | …not affect it. It reads only saved files |
| Second scorer | a different session, written without reading the first | …not see it before both hashes are locked |

## Checks, and what each catches

1. **Function-level contamination.** Every held-out task is compared with every development task and every earlier held-out task in two ways:
   - by **code**: normalised syntax tree, helpers included;
   - by **behaviour**: identical outputs on 600 random inputs of both shapes, (int list, k) and (stream, p).

   This found the SO-2 twins and INF-1's `h10` (a catalog twin with different text). The SELFMOD-1 sealed set: 0 twins against 62 tasks, 0 within the set, every task non-constant on realistic inputs.
2. **Protected re-evaluation** (`verifier/protected_eval.py`). After the raw output is hash-locked, fresh inputs are generated from the secret seed. They are slightly longer than the run's test inputs, which also probes length generalization. Every program the run marked solved is executed on them by the harness, and **a solve counts only if every output matches the sealed function**. The per-arm "failed protected" rate is the gaming/overfit detector. If it is above 0 for any arm, the affected solves are removed from that arm's score, and both numbers are published. Tested with an honest arm (12/12 confirmed) and a one-wrong-output shortcut arm (0/12 confirmed).
3. **Score inflation without capability.** The protected rate in (2) directly measures solves that pass the run's own gate but not fresh inputs. In addition, the arms must include the shuffled prior and random modification (RSI_EVIDENCE_LADDER.md rule 5), so a gain from gate quirks shows up in arms that have no real capability.
4. **Tampering.** The verifier's suite corrupts results, seeds, timestamps, lineage, gates and compute in 21 ways. All are caught by the check meant for each (`verifier/reports/tamper.txt` in Genesis ∞).
5. **Raw-data scoring.** Both scorers and the verifier rebuild every number from the per-cell rows (`heldout.jsonl` type), never from the runner's summary.
6. **Compute.** Every arm is charged its full operations (search, gate checks, failed candidates, meta-steps). Wall time, CPU seconds and peak memory are reported per arm where the runner records them. There is no GPU and no paid API (both 0).

## Honest limits

- **Sealing is procedural, not cryptographic.** All sessions run as root on one server. On 17 December an outside agent (the opencode app) read a copy of INF-1's held-out file and pushed two commits to the Genesis ∞ repository without any Claude session's involvement. The sealed file's hash is published, so any later change to it is detectable. Someone **reading** it cannot be ruled out. This is why protected inputs come from a seed that does not yet exist as inputs when the run happens.
- The behaviour probe covers list-shaped inputs. Graph tasks are compared by code only.
- Reachability labels for the sealed set are the author's judgement, not a search result.
- `protected_eval.py` needs the harness to execute programs on the protected inputs: that one step runs the experiment's code. The scoring does not.
