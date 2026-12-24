# Contribution cards

Use only relevant fields in Lite mode. In Full mode make one card per serious route. Keep a decision record even when no run is needed.

## Candidate card

| Field | Decision |
| --- | --- |
| Problem | Who needs the capability, what fails and under which conditions? |
| Closest work | What is inherited or equivalent? Which difficulty remains? |
| Change and mechanism | What changes and why should it help? |
| Rival explanation | Could a simpler change explain the observation? Where do predictions differ? |
| Value | Which measurable benefit, capability or insight matters? |
| Contribution | What are the minimum and stretch claims? What would defeat each? |
| Feasibility | Which data, access, supervision, implementation effort, compute and time are required? |
| Decisive test | Which comparator, population, outcome and rule distinguish explanations? |
| Decision | Pursue, freeze, revise, defer or stop. Record evidence, costs, fallback and owner. |

For a combination, compare the components alone and the simplest combination before attributing gains to their interaction. For an adaptation, test whether the change resolves a specific mismatch. Retain trade-offs.

## Selection history and blind validation

If inspection of multiple comparisons or ablations determined the winning formula or configuration, mark it `observed-winner (needs blind test)`. Stop tuning it or its derivatives on familiar development data or scenarios, including small exploratory probes.

| Record | Required evidence |
| --- | --- |
| Discovery | All alternatives inspected, selection metric, choice and exposed sources |
| Freeze | Exact formula, version, hyperparameters, inputs, preprocessing, fitting rule, seeds, thresholds and time of lock |
| Blind panel | Independent unexposed holdout or fresh benchmark, source-unit disjointness and exposure audit |
| Decision rule | Comparator, metric, failure policy and acceptance criterion declared before access |
| Execution | Verify the lock. Apply the frozen protocol with zero tuning. Record coverage, deviations, evidence source and first exposure. |

Choose the panel for scientific relevance. Check eligibility from metadata without viewing outcomes. Reshuffling or relabeling familiar sources cannot restore independence. Without a clean panel, keep the candidate frozen.

- **Pass.** Only a valid blind pass allows consideration of formal adoption or broad scale-up. Limit claims to the verified scope.
- **Fail.** Preserve the failure and close the unsupported claim. Never keep trying benchmarks until one passes.
- **Inconclusive or invalid.** Retain the pending label and explain the gap. A revised candidate needs a fresh lock and independent evaluation. Never tune on revealed outcomes.

**Example.** A winner selected from an exploratory comparison needs the freeze even with equal budgets. A prespecified rule evaluated once under its original criterion remains prespecified. Selecting a different winner after seeing results changes its status.

## Stop/pivot card

| Question | Record |
| --- | --- |
| What persists? | Phenomenon, prevalence, affected conditions and strongest comparator |
| What competes? | Rival explanations, opposing predictions, closest work and mathematical equivalence |
| What would decide? | Decisive outcome, existing evidence, reason to avoid another run or the missing test |
| What changes next? | Pursue, revise, close or broaden the search. Give the reason, unresolved question and owner. |

For an engineering gain, state which scientific claim another test could establish. Stop if no outcome changes a decision. Preserve negative findings and pursue a new question only if it differs scientifically.
