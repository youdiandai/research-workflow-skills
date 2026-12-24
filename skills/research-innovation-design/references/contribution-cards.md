# Contribution Cards

Create a compact card for each serious candidate, not a long list of speculative modules.

- **Problem:** Who needs the capability, and what specific difficulty prevents it?
- **Closest prior work:** What already solves part of the problem? What is inherited?
- **Proposed change:** What exactly differs, and why is that difference necessary?
- **Mechanism:** What causal or mathematical explanation predicts a benefit?
- **Value:** Accuracy, efficiency, robustness, usability, scientific insight or another measurable outcome.
- **Evidence needed:** Which matched baseline and discriminating experiment test the explanation?
- **Alternative explanation:** What simpler change could produce the same gain?
- **Feasibility:** Data/access, supervision, implementation effort, training and inference cost.
- **Smallest informative test:** A development-only check that can reject an unpromising direction early.
- **Decision:** Pursue, revise, defer or stop, with reason and observed evidence.

## Examples of evaluation logic

A known calibration model adapted to a new sensing task may be a contribution when the task creates a distinct ambiguity, the adaptation resolves it and appropriate experiments establish the benefit. Merely changing the dataset name is not the same contribution.

Combining familiar components can be valuable when their interaction addresses a defined failure mode. Compare against the components alone and a simple combination before attributing gains to the proposed interaction.

A method can be useful without leading every metric. Identify the actual advantage and trade-off from results rather than hiding failures or assuming that narrower claims alone repair missing evidence.

## Stop/pivot card
Phenomenon and prevalence | strong existing comparator | rival explanations and opposite predictions | prior equivalence/closest work | decisive outcome | no-run reason or required experiment | decision: pursue / revise / close / broaden literature | unresolved question and owner. If the best current result is merely engineering improvement, state what new scientific claim a further experiment would establish, or stop that line. A negative result can motivate a scientifically different question; it does not authorize repeating variants of a rejected hypothesis.
