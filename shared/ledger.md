# Research Ledger

Faraday's Diary + Index for the qlibQuantExp project. Append-only. Schema in `skills/qx-research-ledger/references/ledger_schema.md`.

**Cumulative `kind=sweep_done` count (n_trials):** 0 at file creation.

---

## 2026-05-22

| id | kind | key | context |
|----|------|-----|---------|
| 1 | `anchor` | sha=`3675090` ic_raw=0.0706 rank_ic=0.0786 | macV2 baseline frozen on CSI300 t+5 (`Ref($close,-5)/Ref($close,-1)-1`); 5-seed median; current=true; cites `analysis/night_plan_master.md` §0 |
| 2 | `decision` | adopt `research/macV2-night` with Tier-1 patch set | A1 (temporal evidence readout, 4-arm: last/mean/static_attn/regime_attn) + A3 (weight EMA, decay rampup) + D1–D4 (diagnostics); cites `analysis/night_plan_change_set.md` |
| 3 | `decision` | demote A5 (stable layer_summary) to Tier-2 | measurement-first principle: cannot fix without first measuring chunk inconsistency via D4; cites `analysis/night_plan_dialectic.md` §3 |
| 4 | `decision` | reject B2 (antisymmetric expert init) | self-attack showed it would INCREASE expert correlation rather than decrease — opposite of intent; cites `analysis/night_plan_dialectic.md` §5.8 |
| 5 | `decision` | harden A1 ablation from 2-arm to 4-arm | force head-to-head: `last_step` vs `mean_t` vs `static_attn` vs `regime_attn` to attribute regime-conditioning cost separately from attention-pooling cost; cites `analysis/night_plan_dialectic.md` §1 |
| 6 | `decision` | macV3 hierarchical state field set to `status=deferred` | rejected as monster-barring bundle in `hardcore.md` RF-2026-05-22-01; cites `analysis/macV2_vs_macV3_quant_algorithm_diff.md` |
| 7 | `decision` | install qlibQuantExp-skills v0.1 (6-skill imagination package) | 4 imagination + ledger + skill-creator; lineages: Gentner / Popper / Faraday / Lakatos / Anthropic skill-creator / Reflexion; cites `~/.claude/plans/skills-anthropic-skills-sota-skills-sot-greedy-gadget.md` |

---

## Future entries

Append below using the same column shape (`| id | kind | key | context |`). The `id` field is globally sequential (continue from 8). Group rows under `## YYYY-MM-DD` date headings; create the heading when needed.

The 5 entry kinds: `anchor` / `sweep_start` / `sweep_done` / `result` / `decision`. Use `correction` (with `cites: prior_id`) to fix a wrong prior row — never edit in place.

*— end of ledger header —*
