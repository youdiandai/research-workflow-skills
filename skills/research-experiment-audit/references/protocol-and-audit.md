# Experiment protocol and audit ledger
## Minimal manifest
Scientific question; primary outcome; model/checkpoint identity; data manifest; split unit; training/development/test IDs; feature and target definitions; transforms/coordinate frames; method information group; fitting/selection budget; thresholds; fallback; metric formula/units; planned sample count; resource constraints; resume pointer.

## Result audit
Planned rows | present rows | unique keys | excluded rows with reasons | fallback rows | prediction provenance | label alignment | independent metric calculation | per-group values | aggregate weighting | uncertainty method.

## Fairness matrix
Method | provenance category | observed inputs | learned information | prior knowledge | privileged information | temporal/context access | resource budget | shared representation | deployment feasibility. Explain each additional-information condition rather than collapsing all into one ranking.

For computer-vision localization, specialize the input columns to RGB, depth, pose, true dimensions, map, temporal frames, training labels and test truth. For other disciplines, use the corresponding measurements and assumptions rather than requiring vision-specific fields.

## Gap repair
Intended question | mismatch or missing data | feasible bounded repair | resources/authorization | preserved evidence | selection safeguards | stopping criterion | verified outcome or concrete blocker. Do not substitute presentation changes for an available scientific repair.

## Decision record
Observation -> competing explanations -> smallest discriminating experiment -> split/selection safeguards -> outcome -> supported claim -> unresolved boundary. Do not convert “does not win everywhere” into “no contribution,” or one successful stress test into general invariance.

## Repair record
Original failure; preserved artifacts; numerical versus scientific change; revised settings; development-only validation; independent reviewer; new output identity; protocol difference. Retain failed conditions in the report.

## Feedback conversion
Generalize a useful comparison or leakage check without exporting project-specific scores, hidden data, private file paths or identities. Re-test rules against cases with different information assumptions.

## Continuation admission record
Prior result and artifact | current branch | latest user scope and operation limits | competing explanation | decision affected | required complete population | missing evidence and repair | own/other task identity | actual allowed execution | result or blocker | next decision.
Example behavior: a requested complete vehicle-and-pedestrian comparison must not silently become vehicles-only when an intermediate file is missing. A read-only manuscript audit must never trigger new inference or training. A 1% change under a different training budget is not automatically method evidence.
