---
name: research-innovation-design
description: Find and evaluate research contributions, compare a method with prior work, choose a discriminating experiment and decide whether to pursue, freeze, revise or stop a candidate after exploratory results.
---

# Research Innovation Design

## Choose scope before proposing work

- **Lite mode** covers a single question, a 15-minute probe or a one-table recalculation. Give the relevant observation, uncertainty and next decision. Skip the full card set.
- **Full mode** covers formal project launch, complete main-table review or cross-benchmark validation. Use [contribution-cards.md](references/contribution-cards.md) to compare serious candidates and define the decision before committing resources.

Use the requested language, including Chinese. Respect the latest scope, pause and write restrictions. A design request grants no permission to run, train, infer, download, share or change the system. Apply the same selection safeguards in both modes.

## Recover the question

Read the intended task, prior decisions, actual evidence, negative results and constraints. Separate untested ideas, implementation failures and empirical rejections. Identify who needs the capability, what makes it difficult and the outcome that would matter. Preserve the user's intended contribution when viable. One weak subgroup warrants diagnosis before a change of direction.

When progress stalls, find a reproducible phenomenon in individual cases and distributions. Compare the strongest relevant published method and the simplest credible rival. Separate measurement limits, existing method behavior, optimization and information limits. For each plausible explanation write a contrasting prediction and a result that would refute it.

Use `research-literature-review` as needed to compare the closest prior work, alternative terminology and equivalent formulations. State the scope of the search. Check whether prior evidence already resolves the question. Use `good-question` when available for focused falsification.

## Freeze a post-hoc winner before further development

If a configuration, formula or combination wins **after inspecting multiple comparisons or ablations**, label it exactly `observed-winner (needs blind test)`. Preserve all trials, selection criteria and exposures. Stop tuning the winner and its derivatives on familiar development sets, cases or conditions. A new name, nearby coefficient or recombination does not reset exposure.

1. **Freeze before access.** Lock the formula, hyperparameters, inputs, preprocessing, decision thresholds, comparators, primary metric and pass or fail rule. Record the version and selection history.
2. **Validate blind with zero tuning.** Use an independent, unexposed holdout or a fresh benchmark chosen for scientific relevance. Verify disjoint source units and no previous use for selection. Apply the frozen procedure without tuning, choosing variants or changing the endpoint after access.
3. **Decide after validation.** Require a valid pass before considering formal adoption or broad scale-up. If no clean set exists, keep the label and seek fresh evidence. Record failures and inconclusive results. Do not shop for a favorable test, tune on revealed outcomes or call an exposed panel blind again.

The freeze takes precedence over exploratory advice below. A genuinely prespecified candidate can follow its planned validation. A proposal, a development win and a blind result represent different levels of evidence.

## Judge the contribution

Write a falsifiable hypothesis connecting a documented gap, specific change from the closest work, mechanism, intended conditions and measurable benefit. Identify the minimum independently useful contribution, a stronger stretch claim and the result or prior overlap that would invalidate each.

Consider new mechanisms, meaningful improvements, principled combinations, task adaptations, efficiency gains, empirical findings and evaluation designs. Explain the nontrivial mismatch or interaction that makes a change useful. Credit inherited components. Renaming, arbitrary stacking, routine transfer or an advantage from extra information alone cannot establish methodological novelty.

Assess novelty, scientific or practical significance, technical soundness and evidence separately. Treat venue fit and fallback targets as planning decisions. Prestige and journal tiers do not measure novelty or guarantee acceptance. Distinguish achievable performance from an oracle bound. A runtime gain can matter if it enables a capability or supports a defined efficiency claim at equal quality.

## Choose a test that changes a decision

Compare a few genuinely different routes by scientific payoff, chance of credible evidence and feasibility. Estimate data, annotation, implementation, training and inference costs. Prefer a focused change when time or resources are tight. If necessary inputs are unavailable, seek a principled alternative while preserving the question.

Before a substantial build, specify the nearest comparable external method, a feasible shared protocol, the strongest rival explanation, the smallest informative falsification test, a fallback and a stopping decision. State which outcome would change the claim or next investment. Reuse decisive existing evidence. Choose an authorized, informative repair over repeated miniature tests.

Choose populations and stress conditions from the intended use. Separate feature value, representation, proposed mechanism and overall performance through targeted controls and a strong direct alternative. Avoid exhaustive ablations when a smaller set distinguishes the explanations. Declare additional information and address actual comparison gaps before presenting a result.

Hand the selected hypothesis, rival, decision rule and fallback to `research-experiment-audit` for baseline admission, symmetric tuning, preflight before any pilot, training or inference, and independent metric checks.

## Decide, stop or pivot

Label candidates as proposed, implemented, supported, unsupported or unresolved. Retain the special freeze label for any pending observed winner. Give the strongest supported contribution, its scope and material contrary findings. Never turn selective reporting, split tables or polished wording into evidence.

When a hypothesis fails, use the stop/pivot card to close it or define a scientifically different question. Broaden the literature and candidate mechanisms if needed. Preserve failed attempts and their reasons. Reopen a rejected direction only when new evidence changes the decision.

Record the decision and its evidence privately. Pass verified claims to `evidence-led-manuscript` and mechanism details to `research-figure-workflow` when needed. Keep private results, credentials and unpublished details out of shared skills.

## Improve from feedback

- Review explicit feedback after each round. Keep author acceptance, technical verification and untested proposals distinct.
- Keep private material out of reusable rules. Test transferable lessons on a fresh task and a counterexample.
- Update only an authorized personal skill, preserving its previous version. Otherwise propose the change or record why none is needed. Leave system and plugin skills and custom instructions untouched.
