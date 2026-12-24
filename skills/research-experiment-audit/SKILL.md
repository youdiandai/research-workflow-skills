---
name: research-experiment-audit
description: Design, resume and independently audit research experiments. Use for external baselines, leakage, preflight checks, matched tuning, blind validation, ablations, metric recomputation and deciding which claims the results support.
---

# Audit and Advance Research Experiments

## Choose scope and freeze authorization

- **Lite mode** covers a single check, a 15-minute probe or one table recomputed from existing outputs. Report the question, evidence, result and limits. Skip unrelated forms.
- **Full mode** covers formal project launch, complete main-table audits and cross-benchmark validation. Trace each claim to its protocol, comparison and decision.

Use [protocol-and-audit.md](references/protocol-and-audit.md) for Full audits and before any launch. Respect the latest handoff, branch, write boundaries and explicit permissions for preparation, training, inference, writing and packaging. A pause or read-only request forbids launching even a diagnostic pilot. Skip launch checks for a review confined to existing artifacts. Scope never grants permission.

Read prior protocols, code, caches, artifacts and live task records. Distinguish planned, running, failed, blocked and completed work. Verify ownership, execution host, progress and outputs before resuming only missing work. A denied process query leaves status unknown. A prepared implementation or scheduled job proves no result.

## Preflight Gate (5 minutes)

Before **every start or resume of training, inference or a pilot**, including Lite probes and blind runs, perform all four checks below. Reuse current verified manifests, refresh live readings and record any unresolved checks. The five-minute target never grants automatic clearance.

1. **Data integrity.** Compare unique usable local samples with the official full benchmark by version, split and condition. Report the ratio and missing conditions. Warn immediately on tiny or single-condition subsets. Never generalize them to the full benchmark. Check damaged files, anomalous archives and duplicates across splits and variants.
2. **Storage.** Check free space and allowed write roots. Before setup, explicitly redirect environment variables for package, framework weight, compiled extension and temporary caches into authorized project workspace directories. Verify effective destinations, including workers. Prevent implicit writes to the system volume.
3. **Memory.** Bound peak memory including decompression, workers and copies. Stream or batch large inputs. Check available memory, swap or pagefile pressure and system-volume headroom. Avoid paging growth that could exhaust disk or disrupt other jobs.
4. **Runtime and compute.** Verify the active interpreter, virtual environment and core dependencies. Immediately before dispatch inspect other jobs, live GPU memory and compute utilization where applicable. Reserve headroom for their peaks. Never preempt another job or risk forcing it out of memory.

If permission, integrity, write boundaries or capacity are unresolved, hold the launch. For **any blocked launch**, report the evidence and give the author two safe options as below. For example, resolve missing resource readings for the original run or prepare a smaller, explicitly scoped probe without starting it. A verified subset supports only its authorized subset question. Never duplicate jobs, overwrite results, delete irreplaceable data or change security settings to make a run fit.

## Review anomalies against the mechanism

Investigate data, calibration and synchronization anomalies, including slight subgroup overruns despite a passing overall median. Trace the issue to the method's actual assumptions and the declared endpoint. Check whether independent timestamps are supported before requiring alignment. Quantify affected units, coverage, subgroup value, threshold, excess, overall median and consequences where applicable.

Honor every predeclared hard limit. A passing aggregate cannot cancel a mandatory subgroup failure. Never relax a threshold after seeing results. If a diagnostic warning leaves the mechanism and protocol intact, retain it and continue only within scope.

When pausing, give the author quantified evidence and **exactly two executable options** with prerequisites, cost, next check and effect on the claim. First, retain the current protocol and report the exception under its existing aggregate rule only if permitted. Repair verified defects or record a genuine failure. Second, offer a clean alternative protocol or dataset. Await the author's choice before the affected action.

## Admit external baselines before scaling

Use primary sources to verify recent strong methods for the same task, including a current leader where supported. Classics can supplement recent eligible work. Document any gap and limit competitiveness claims.

Admit only an identifiable published or established method faithfully evaluated end to end on the declared panel. Prefer official code. Verify a reference case, record provenance and adaptations, then prove a common input, output and metric path on real samples. Account for every planned unit, including failures and abstentions under a common policy. A demo, partial port, in-house shortcut or unfinished prototype cannot qualify.

Separate faithful external methods, adaptations, shared-input controls, ablations and privileged references. Core changes or materially different information exclude a method from the matched external group. Before scaling establish a runnable fair external comparison or mark it blocked. Try a bounded reproduction or justified alternative. Do not scale a blocked comparison. Return an unresolved comparison or failed central signal to `research-innovation-design` for a stop or pivot decision.

## Protect independence and freeze observed winners

Split at the actual leakage unit, including shared sources and derived observations. Fit on training data, select on development data and log every test exposure. Preserve earlier protocols and results. Renaming a split never restores independence.

Tag any post-hoc winner across comparisons or ablation combinations `observed-winner (needs blind test)`. Stop tuning it or its derivatives on familiar data. Freeze the formula, hyperparameters, preprocessing, selection history, metrics and pass criteria before accessing outcomes. Only a valid zero-tuning pass on an unexposed independent holdout or fresh benchmark permits consideration of formal adoption or scale-up. Log exposure and the verdict. Failure, inconclusive evidence or uncertain independence blocks promotion.

## Match effort in both directions

Predeclare equal tuning budgets in a common unit or a shared capacity lock for all main-table arms. Never undertrain an external baseline or grant any one method an extra grid search or capacity increase. Match inputs, supervision, selection opportunities and failure accounting for the claim. Check convergence. Escalate undertrained arms together under a declared rule.

If needed, use one bounded pilot to check execution and the critical signal. Predeclare its budget, exit, decisive next comparison and stopping rule. A smoke test cannot establish generalization or reject a method. Once ready, choose representative independent groups and scale from the claim, pilot throughput and a credible baseline. Separate changes in information and optimization. Check equivalent formulations and implicit features. Distinguish refitted group ablations from fixed-model decomposition.

Repair missing rows or mismatched conditions within authorization and budget. Preserve failed runs and test exposure. Never mask a gap with a convenient subset, split table, relabeling or invented values. If blocked, disclose the mismatch, adverse evidence and defensible claim.

## Verify independently and hand off

Recompute metrics independently from predictions and labels where available. Check alignment, coverage, duplicates, missingness, fallbacks, units, tails, denominators, uncertainty and pooled versus equal-group weighting. Report full coverage and a common eligible subset when eligibility differs. Never present a test-fitted oracle as deployable or as a proven optimum. State what remains unverified.

Send `evidence-led-manuscript` the claim-to-result map and checked metrics. Keep decisive comparisons and material reversals in the main text. Route verified secondary high-capacity searches, extra ablations and sensitivity diagnostics to the **Rebuttal Bank**. Keep execution logs and hashes in the private engineering record. Record the next decision. Stop once the question is answered and avoid duplicate monitoring.

## Improve from feedback

- Review explicit feedback after each round. Keep author acceptance, technical verification and untested proposals distinct.
- Keep private material out of reusable rules. Test transferable lessons on a fresh task and a counterexample.
- Update only an authorized personal skill, preserving its previous version. Otherwise propose the change or record why none is needed. Leave system and plugin skills and custom instructions untouched.
