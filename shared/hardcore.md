# Hard Core, Protective Belt, and Red-Flag Log

This is the project's Lakatosian manifesto. It is **the** document everything orbits.

**Reading rules:**
- The hard core lists commitments the programme refuses to give up. Touching them = paradigm shift (a different research programme), not a tweak.
- The protective belt is everything else — auxiliary hypotheses that may be modified, even aggressively, without changing the programme's identity.
- The red-flag log records every time a proposed move was rejected for monster-barring (excusing a failed result by redefining what counts).

**Mutation rules:**
- This file is append-only. Never delete prior amendments or red flags.
- Mutations go through `qx-protect-or-relax-the-hard-core`.
- Every mutation triggers a corresponding `kind=decision` row in `shared/ledger.md`.

Initial manifesto authored 2026-05-22 from `analysis/motivation_novelty.md` §3–§4 and `analysis/night_plan_dialectic.md` §6. The hard-core items below are the **strong draft**; the project owner should review and amend them within the first research week using `qx-protect-or-relax-the-hard-core`.

---

## Hard core (initial — to be ratified by the project owner)

These commitments define the RST-MoE research programme. Surrendering any of them means starting a different programme.

### HC-1. Non-stationarity is a structural problem, not noise.

The model treats regime shifts as **changes in the computation path**, not as parameter drift to be averaged through. A regime signal controls *what reasoning happens*, not just *how strongly each input is weighted*. Replacing this with weight-averaging or input-reweighting alone is a different programme.

> Anchor: `analysis/motivation_novelty.md` §1–§3.

### HC-2. Routing is a soft mixture, not a hard switch.

The gate produces a continuous distribution over the two experts. Top-1 hard routing (Switch-Transformer style) is excluded — even when it would save FLOPs. The reason is that the *blend* between time and factor reasoning is itself an object of interest; hard routing throws this away.

> Anchor: `analysis/motivation_novelty.md` §4 "soft mixture, not discrete hard switching"; `analysis/night_plan_master.md` §4 (rejection of Soft MoE / Expert-Choice).

### HC-3. Experts are axis-heterogeneous (time vs factor), not homogeneous FFNs.

The two MoE experts are structurally distinct: one attends over time at each factor, one attends over factors at each time step. Replacing either with a same-shape FFN, or making them both attention-over-the-same-axis, is a paradigm shift.

> Anchor: `analysis/motivation_novelty.md` §4.5 "structural separation … (time-attention vs factor-attention)".

### HC-4. Conditioning is post-LayerNorm with identity-start.

FiLM modulation is applied *after* the block's LayerNorm (so it is not cancelled by Pre-LN), and its projections are zero-initialized so γ≈1, β≈0 at training start. Re-introducing pre-LN gating or non-identity initialization breaks the architecture's stability story.

> Anchor: `analysis/embedding_design.md` §3.4; `analysis/design_analysis.md` §2.

### HC-5. No look-ahead in macro features. Train-only fits.

PCA, RobustScaler, shock thresholds, and any other distributional statistic in the macro pipeline are fit on the **train** split only and then *transformed* on valid/test. `market_state_shift` is set such that day-T features predict day-(T+k) returns; no future bars enter the past-only roll/zscore/Δ features. Violating this voids any KDD-publishable claim.

> Anchor: `analysis/macro_feature.md`; `analysis/design_analysis.md` §3.

### HC-6. *(Open slot — to be added by the project owner)*

Reserved. The owner should add HC-6 if a sixth project-defining commitment exists that does not collapse into HC-1..HC-5. Candidates from the existing analysis docs include: "evaluation must include 5-seed mean±std", "we report no result without HAC t-stat", "we never run two structural changes through one data pipeline at once". Decide via `qx-protect-or-relax-the-hard-core`.

---

## Protective belt (modifiable — may evolve per cycle)

Auxiliary hypotheses and specific design choices that *implement* the hard core but are themselves subject to modification.

| Belt item | Current value | Modification authority |
|---|---|---|
| `d_model` | 128 | any sweep |
| `n_layers` | 4 | any sweep |
| `n_heads` | 4 | any sweep |
| `d_ff` | 256 | any sweep |
| `pooling_alpha` (base) | 0.7 | any sweep |
| `time_tau_init` | 5.0 | any sweep |
| `factor_gate_scale` | 0.5 | any sweep |
| `router_temperature` | 0.7–1.0 | any sweep |
| `router_z_loss_coef` | 0.01 | any sweep |
| `use_alibi` | false | any sweep |
| `value_embedding_type` | `shared_linear` | any sweep |
| `use_feature_selection` (STG) | false | any sweep |
| Universe choice | CSI300 / CSI800 | any sweep |
| Label horizon | t+5 | any sweep (but cross-horizon comparisons are protective-belt evidence, not hard-core test) |
| Time-axis readout | `h[:, -1]` (V2) | currently under Tier-1 A1 ablation |
| Weight averaging (EMA) | off (V2) | currently under Tier-1 A3 ablation |
| Layer summary scope | per-block batch summary | currently A5 (deferred) |

The belt may grow new entries; old entries may be modified through any sweep that respects the hard core. Aggressive modification of the belt is *progressive* (Lakatos).

---

## Red-flag log (monster-barring incidents)

Every time a proposed move was rejected for monster-barring (rescuing a failed result by redefining what counts), it is recorded here permanently. The log exists so the same rescue is not re-proposed by a future-Claude or future-yotta who has forgotten the prior episode.

### 🚩 RF-2026-05-22-01 — macV3 hierarchical state field bundle

**Proposed:** Defend the regime-routing hypothesis by adding global+local hierarchical state + new market-state asset triples + day-summary observers + 4 new conditional branches, all in one diff (15,067 insertions across 42 files).

**Rejected because:** This bundles too many switches under one hypothesis. Per Lakatos's distinction, this is *degenerating*: many auxiliary modifications without producing novel falsifiable predictions. The "core" hypothesis (hierarchical state) cannot be attributed to gain over the baseline because too many co-changes happened simultaneously. This violates the project hard-core principle "never run two structural changes through one data pipeline at once" (candidate HC-6).

**Outcome:** macV3 set to `status=deferred pending V2 incremental exhaustion`. macV2 remains canonical baseline. The night-plan sequence (Tier-1 A1+A3+D1-D4 first, single-axis attribution) replaces V3.

**Cited:** `analysis/macV2_vs_macV3_quant_algorithm_diff.md`; `analysis/night_plan_master.md` §8.

---

## Future amendments

Append below using `## Core amendment YYYY-MM-DD` or `### 🚩 RF-YYYY-MM-DD-NN`. Each amendment must cite (a) the trigger, (b) the prior position, (c) the new position, (d) the cited artifact path.

*— end of manifesto —*
