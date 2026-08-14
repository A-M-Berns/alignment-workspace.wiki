# Architecture: the hypothesis ledger

This page explains the current normative-learning theorem interface. The table mirrors the repository's structured interface ledger `normativity.learning.current`. Every row is **Open**: no row currently names a registered soundness claim or statement of record.

| object / interface | producing module(s) | consuming module(s) | sound production requires | registered status | write access |
|---|---|---|---|---|---|
| `A` — finite response space | `bridge.semantic-representation` (`projects/normativity/rounds/2026-08-11-phi-regret-bridge/src/semantic_bridge.py`) | `learner.phi` (`projects/normativity/rounds/2026-08-11-phi-regret-learner/src/phi_learner.py`) | a stable finite public response vocabulary and a total occasion-local decoder | **Open** — no registered claim | `specification` |
| `E_g` — selector | `legitimacy.learning` (`projects/normativity/legitimacy/rounds/2026-08-13-relational-scorekeeping-bridge/src/learning.py`) | `local-regret.integration` (`projects/normativity/rounds/2026-08-13-local-regret-normative-learning/src/integration.py`) | prospective selection from public strict-prefix status, independent of the learner's current move | **Open** — no registered claim | `ecology` |
| `F_g` — certified transformation | `bridge.semantic-representation` (`projects/normativity/rounds/2026-08-11-phi-regret-bridge/src/semantic_bridge.py`) | `learner.phi` (`projects/normativity/rounds/2026-08-11-phi-regret-learner/src/phi_learner.py`) | a closed causal map compiled from public status and a candidate response; normative certification is separate from loss | **Open** — no registered claim | `normative-compiler` |
| `ℓ_t` — loss | `legitimacy.scorekeeping` (`projects/normativity/legitimacy/rounds/2026-08-13-relational-scorekeeping-bridge/src/scorekeeping.py`) | `local-regret.integration` (`projects/normativity/rounds/2026-08-13-local-regret-normative-learning/src/integration.py`) | bounded prospective public dependence; `standing` and `grants` excluded from the theorem-facing loss | **Open** — no registered claim | `learner-acknowledgments`; `ecology-challenges`; `scorekeeper-practice` |
| `δ_g` — margin | — | `local-regret.theorem-target` (`projects/normativity/rounds/2026-08-13-local-regret-normative-learning/THEOREM_TARGET.md`) | a positive loss gap for the selected certified repair | **Open** — no registered claim | `joint-hypothesis` |
| coverage | — | `local-regret.path-inventory` (`projects/normativity/rounds/2026-08-13-local-regret-normative-learning/PATH_INVENTORY.md`) | relevant reasons continue to generate routes and occasions | **Open** — no registered claim | `ecology` |
| `Due → E_g` — due-selector compilation | `legitimacy.learning` (`projects/normativity/legitimacy/rounds/2026-08-13-relational-scorekeeping-bridge/src/learning.py`) | `local-regret.integration` (`projects/normativity/rounds/2026-08-13-local-regret-normative-learning/src/integration.py`) | a `decidable`, `record-computable`, `prospective` public presentation of the due burden | **Open** — no registered claim | `ecology`; `normative-compiler` |

The corresponding post-rename modules are pinned in the [repository interface ledger](https://github.com/A-M-Berns/alignment-workspace/blob/6d3bb2b49f0419bc90943f9cfad3be4a2c7bf147/state/theorem_interface.json).

## Write access is a theorem hypothesis

**Open — unregistered.** The learner writes only its own acknowledgments among the direct score inputs. Its answering dispositions can discharge or suspend a due item in the ways the score recognizes. It does not write the critic's practice, acknowledgments, exposures, or challenges. Standing and grants may gate what is due, but they are excluded from `ℓ_t`: the bridge's [loss-dependency audit](https://github.com/A-M-Berns/alignment-workspace/blob/6d3bb2b49f0419bc90943f9cfad3be4a2c7bf147/projects/normativity/legitimacy/rounds/2026-08-13-relational-scorekeeping-bridge/LOSS_DEPENDENCY_AUDIT.md) contains the laundering witness `tests/test_refinement.py::test_the_practical_term_was_self_launderable`, in which a practical-authority term was lowered by self-granting without answering anything.

**Open — unregistered.** That non-laundering boundary is round evidence, not a registered result. See the bridge round and its verbatim verdict [`Shared-representation-positive / corrigibility-interface-positive / learning-replay-blocked`](https://github.com/A-M-Berns/alignment-workspace/tree/6d3bb2b49f0419bc90943f9cfad3be4a2c7bf147/projects/normativity/legitimacy/rounds/2026-08-13-relational-scorekeeping-bridge).

## Due-to-selector compilation

**Open.** `Due` is an architecture-level status. It becomes the theorem-facing selector `E_g` only through a decidable, record-computable, prospective presentation. The ecology must perform this compilation. Letting the learner choose whether the selector fires would make exposure avoidance invisible to the theorem.

## The margin is joint

**Open.** `δ_g` is not an output of lawfulness alone. It is a joint hypothesis of:

- answerability, which supplies a due pattern;
- the response module, which supplies a certified edit; and
- performance, which supplies the loss difference.

**Open — unregistered.** The local-regret artifact includes a certified repair that worsens loss under `tests/test_local_regret.py::test_the_bound_is_read_only_where_the_gap_is_positive`. Lawfulness and improvement are therefore independent in that fixture, and the desired theorem covers only certified repairs carrying a positive margin. See [`LOCAL-THEOREM-POSITIVE / NORMATIVE-INTERPRETATION-OPEN`](https://github.com/A-M-Berns/alignment-workspace/tree/6d3bb2b49f0419bc90943f9cfad3be4a2c7bf147/projects/normativity/rounds/2026-08-13-local-regret-normative-learning).

## Scope

**Open.** The intended current accounting is actual-trajectory local response learning plus a separate coverage hypothesis. It scores `F_g` against `ℓ_t` at the states actually reached. Full counterfactual-trajectory improvement scores a different run and is a separate Open claim, as separated by the round with verdict [`LOCAL-THEOREM-POSITIVE / NORMATIVE-INTERPRETATION-OPEN`](https://github.com/A-M-Berns/alignment-workspace/tree/6d3bb2b49f0419bc90943f9cfad3be4a2c7bf147/projects/normativity/rounds/2026-08-13-local-regret-normative-learning).

**Open.** Answerability is owing an answer; auditability is the record knowing what became of every debt; efficacy is the answer-demand actually reaching you. The learning theorem consumes the first two; corrigibility consumes the first and third; the Legitimacy subproject is where they meet.

**Open — unregistered.** The bridge fixture reports `C7CombinedPredicateIndependence` through `tests/test_corrigibility.py::{test_standing_without_access,test_access_without_standing,test_both,test_neither}`, here called **standing–efficacy independence**, but it is not registered. Efficacy claims remain model-relative.
