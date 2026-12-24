---
name: research-innovation-design
description: Develop and assess scientific contributions from literature, existing methods and experimental evidence. Use for finding research directions, evaluating novelty, improving a method, choosing high-value adaptations or combinations, and planning focused experiments to validate a proposed contribution.
---

# Research Innovation Design

Find a meaningful scientific problem and a feasible way to advance it. Keep documentation in English and respond in the user's requested language, including Chinese.

## Frame the opportunity

1. Recover the intended task, existing method, actual results, previous attempts, data and resource constraints. Distinguish untested ideas, implementation failures and empirical negative results. Do not restart rejected work without a specific reason.
2. State the practical or scientific difficulty before proposing modules. Identify the operating assumptions that cause the difficulty and the outcome that would matter to the intended audience.
3. Read the closest prior work and current alternatives using `research-literature-review` where needed. Compare mechanisms and information conditions, not just paper titles. Treat novelty judgments as scoped to verified literature rather than declarations that something has never been done.

## Require a decision-changing question before another run
When a direction stalls, do not start with the previous architecture or a list of add-on modules. Use a strong published reference or simplest credible rival to identify a reproducible, consequential phenomenon; inspect the actual examples and distributions, not just average gains. Separate data/measurement limitations, existing architectural behavior, optimization and genuine information limits. For each serious explanation write a contrasting prediction and a result that would disconfirm it. Check whether existing literature or an equivalent mathematical formulation already explains the effect; use good-question if available for question framing and reviewer-level falsification.

A proposed run must answer a question whose outcome changes the scientific claim or next investment. Record the most credible competing explanation, nearest published method, decisive comparison, fall-back alternative and stopping decision **before** execution. Distinguish an ideal/oracle upper bound from achievable performance. If existing evidence already discriminates the explanations, do not re-run. If a result only improves runtime, a single favorable slice or a weak internal control, do not automatically promote it to a new scientific contribution. Engineering work remains useful when it enables a genuinely new capability or supports a defined efficiency-at-equal-quality claim.

Do not treat cheapness as the objective: prioritize expected scientific payoff, the probability of obtaining credible evidence and feasibility together. A small diagnostic is valuable only if it informs a path to a complete method or a meaningful finding. If a larger controlled experiment or data repair is needed and authorized, prefer that over indefinite micro-tests. When a hypothesis is rejected, explicitly close or reformulate the branch; broaden the literature and candidate methods rather than tuning the same failure repeatedly. Do not manufacture a positive narrative to meet a publication schedule.

## Judge contributions constructively

4. Recognize several legitimate contribution forms: a new mechanism, a meaningful modification, a principled combination, a task-specific adaptation, an efficient formulation, a new empirical finding, or a useful dataset/evaluation design. Existing components do not automatically invalidate innovation.
5. Conversely, do not treat a new name, a new application label, arbitrary module stacking or a small metric increase as sufficient evidence of contribution. Identify what changes, why it addresses a real difficulty, and what useful knowledge or capability results.
6. Assess novelty, practical significance, technical soundness and evidence separately. Do not use journal quartiles or venue prestige as mechanical novelty thresholds. Consider the target venue's scope and likely expectations without guaranteeing acceptance.
7. Begin with the strongest supportable contribution and a path to substantiate it. Keep the user's intended methodological contribution central when viable; do not automatically replace it with an applicability-boundary study because one category loses. Use targeted diagnosis to strengthen the method first, and propose a different paper focus only when evidence and the user's goals warrant it. Do not turn assessment into a catalogue of defensive qualifications. Preserve contradictory findings and material assumptions, but place them where they clarify interpretation.

## Set the publication contribution before implementation

Use the nearest-prior matrix and comparator inventory to write one contribution hypothesis in the form: under specified conditions, a specific change addresses a documented gap relative to the closest work and produces a measurable benefit. Write the minimum independently useful contribution, the stronger stretch contribution, the intended and fallback venue tiers when relevant, and the result or prior-art overlap that would make each claim untenable. Venue tiers are planning targets, not novelty scores or promises of acceptance.

Before a substantial build, identify a truly comparable external method, a feasible common evaluation protocol and the cheapest falsification test, including resources and required inputs. Exploratory inspection and small pilots are allowed before the decision. If the delta is only a name, a direction reversal, a routine transplant, or an advantage supplied by extra information, redesign or stop unless a scientific or practical distinction can be tested. Hand the selected hypothesis, comparison, decision rules and fallback to `research-experiment-audit`; do not ask the manuscript stage to manufacture a contribution from finished runs.

## Design a small set of valuable candidates

8. Use [references/contribution-cards.md](references/contribution-cards.md) to compare a few genuinely different routes. For each, connect problem → change → mechanism → expected value → discriminating evidence. Include a simpler alternative and the closest established method.
9. Prefer focused, high-return modifications when the user prioritizes submission, training cost or time. Estimate data, annotation, implementation, training and inference costs. Do not recommend a large redesign merely to appear more novel.
10. Identify the critical assumption and the cheapest informative test before scaling. If a proposal requires unavailable data or supervision, seek a principled feasible alternative rather than quietly changing the research question.

## Plan decisive validation

11. Design experiments around claims before drafting the paper. State which question each experiment resolves, its controls, data split, metrics and interpretation. Use matched inputs/training budgets where the claim requires them; explicitly account for additional information when it is part of the comparison.
12. Separate feature usefulness, representation choice, correction mechanism and overall performance. Include targeted ablations and a strong direct alternative so a gain cannot be attributed to an unexamined advantage. Do not require every possible ablation when a smaller set discriminates the mechanisms.
13. Choose data and stress conditions from the intended application and hypotheses, not by searching for datasets where the method wins. Fix selection procedures on training/development data and preserve an independent test. Apply comparable tuning effort to competitive baselines.
14. If a claim lacks adequate evidence, first consider feasible supplementary experiments, corrected implementation or necessary data collection. Do not conceal the gap with unusual table divisions, renamed baselines, selective reporting or excessive supplements. If the test contradicts the hypothesis, revise the scientific explanation or method and report the result honestly.
15. Hand detailed execution and independent verification to `research-experiment-audit`. Keep resource-intensive runs, downloads, external sharing and system changes within the user's authorization. A proposal is not an executed or validated experiment.

## Turn the result into a contribution

16. Label candidates as proposed, implemented, supported, unsupported or unresolved, based on actual evidence. Distinguish best observed configuration from a claim of universal superiority.
17. Write a concise contribution statement explaining the addressed problem, meaningful change and demonstrated value. Cite inherited methods. Use `evidence-led-manuscript` for the full article and `research-figure-workflow` for diagrams; supply a mechanism/evidence handoff instead of duplicating those skills.
18. Maintain a short decision record of tested ideas, outcomes and reasons for selection. Preserve negative findings so later revisions do not repeat failed work. Update the reusable skill through the personal-skill workflow when feedback reveals a general lesson; keep private results, credentials and unpublished project details out of shared skill files.
