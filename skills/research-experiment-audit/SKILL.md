---
name: research-experiment-audit
description: Design, resume and independently audit research experiments and comparisons. Use for baseline completeness, data leakage, reproducibility, dataset/model version reconciliation, feature ablations, negative results, resource-safe experiment continuation or determining which paper claims results support.
---

# Audit and Advance Research Experiments

## Establish the evidence inventory
Read prior protocols, code, result artifacts and active-task records before proposing new work. Use [protocol-and-audit.md](references/protocol-and-audit.md) as the compact ledger. Distinguish completed, running, failed, blocked and only planned work; never infer process absence from a denied process query or infer a result from a schedule. Inspect existing caches and previous comparisons before rerunning.

## Connect experiments to the research argument
Before proposing runs or organizing results, identify the research problem, proposed mechanism and supported contribution. Assign each experiment group a specific question, comparison and decision rule. Use this map to prioritize gaps that matter to the paper, not to maximize the number of methods or tables.

## Freeze the operation scope and make progress meaningful
At each round, read the current handoff and evidence ledger, check the requested branch and authorized activity (read-only, preparation, inference, training, writing, or packaging), and record the latest binding decisions. An explicit pause or no-training/no-inference scope overrides initiative; never run a convenient diagnostic that violates it. A completed result must be traceable to actual artifacts, not a proposed plan or a previous-round report. If separate agents/computers are involved, identify owner, actual execution host, input provenance, return artifacts and responsibilities. Do not repeat completed stages; resume only missing eligible work.
Record durable direction-level decisions and evidence that changed them; do not promote transient operational choices into project consensus. Keep a concise private project log and update it before handoff. Long-running work should expose actual progress and meaningful blockers without re-running or issuing empty status messages.

## Specify a defensible comparison
Record the task/output reference point; model architecture, checkpoint and training provenance; data version; train/development/test split; input information; preprocessing; budget; metrics and failure policy. Separate algorithm families from checkpoint configurations.

### External baseline admission for the main comparison

Use the literature shortlist to prioritize recent strong published methods that address the same task, including a verified current leader where applicable. A classic can anchor the comparison, but does not replace a strong recent eligible method. If no recent candidate can be run fairly, record the reason and narrow any claims about competitiveness with current work.

An external baseline must be an identifiable published or established reference method, implemented faithfully enough to complete its end-to-end prediction and evaluation on the declared evaluation panel. Prefer the authors' implementation; otherwise document the implementation provenance and verify fidelity on a published or reference case. Before the main method is scaled, establish at least one fair, runnable external comparison or explicitly mark the external comparison as blocked. Record original-task fidelity, allowed adaptations, expected and evaluated coverage, comparable inputs and supervision, output definitions, metrics, and failure handling. A completed method may legitimately abstain or fail on some samples, but account for all planned samples in the reported coverage and common failure policy.

A partial port, smoke test, unfinished research prototype, or in-house shortcut is not an external baseline and must not appear as one in the main table. Keep smoke tests and prototypes as diagnostics; keep same-backbone variants, shuffled inputs, and removed components as internal controls or ablations; keep privileged-input references separate. If a comparator needs a change to its core method or materially different information, label it as an adapted or unmatched comparison and keep it out of the primary matched external table. Having source code, getting one demo to run, or successfully running a subset does not establish full comparison readiness.

Group comparisons as external faithful reproduction, explicitly adapted external method, shared-input control, ablation, or privileged/oracle reference. Match train/test information where testing a mechanism. Disclose extra maps, temporal frames, true size, ground truth or other priors rather than pretending all methods receive the same information. A strong shared-feature control is useful for isolating a contribution, not an unfair external competitor or proof of originality.

Check splits at the actual leakage unit: scene, route, sequence, frame, identity or shared capture. Different object IDs from the same image do not establish independence. Fit on training data, select on development data, and record test exposure. A revised protocol is allowed when scientifically justified, but preserve old results and declare new selection/exposure; never quietly reclaim independence or let a frozen protocol become an excuse to avoid a useful test.

## Qualify the comparison before scaling

Start from the contribution hypothesis and planned external comparator. Before full proposed-method runs, reproduce a small reference case with the official implementation where available, document versions and observed outputs, then prove a common data/output/metric path on real inputs. Run the cheapest mechanism or signal-validity test before scaling. Lock split units, train/inference information, budget, failure accounting, claims and decision criteria. Keep original, adapted, internal-control and ablation results distinct; an adapted or internal control cannot substitute silently for the closest external test.

When the original baseline is unavailable, try a bounded faithful reproduction or choose an independently defensible comparator and record why. If no credible comparison exists or the key signal fails, return to contribution design instead of expanding a mismatched protocol. Deliver a claim-to-result map and an independently checked coverage and metrics ledger to `evidence-led-manuscript`.

## Give pilots a decision and a budget

Use one bounded pilot to check execution and invalidating assumptions. Declare its exit, the first decision-quality run, and any matched escalation before execution. A tiny overfit, a few correlated frames, or an optimization smoke test does not establish generalization or justify rejecting a learned method. Once the hard checks pass, move directly to a representative matched run with enough independent groups and coverage for the claim; choose the scale from task, pilot throughput and an established baseline, not a universal sample count. If both arms are undertrained, increase their budgets together under a predeclared rule. If the bounded check finds a real defect, repair that defect; do not repeat arbitrary miniature variants as a substitute for the decisive experiment.

## Match evidence, not just model names
When a scientific question requires the same population, do not silently substitute a convenient subset, omit a class or mix aggregations because an intermediate artifact is missing. Identify the missing rows and regenerate or acquire the minimum authorized compatible evidence, then compare the original and repaired protocols. A partial pilot is allowed when explicitly labeled; it never substitutes for the complete claimed comparison. Train and tune strong direct alternatives and external comparators sufficiently under a justified matched budget; report convergence/validation trends, not just a fixed step count. When changing multiple factors (e.g. information content and optimization), isolate them or use a crossed design if that would change the conclusion. Check mathematical equivalence and implicit features before attributing gains to a new mechanism. For resource constraints, record free space, peak memory, cache/temporary paths and OS paging risk; stream data and avoid disrupting other tasks. Verify that a prepared implementation or passed CPU check is not reported as executed GPU training.

## Fix remediable comparison gaps
When data coverage, training organization, inputs or evaluation conditions prevent the intended fair comparison, first assess a bounded repair: reuse compatible artifacts, refit under matched conditions, evaluate missing categories or collect genuinely necessary data. Within existing authorization and resource limits, prioritize a feasible decisive repair over merely narrowing wording or rearranging tables. Document scope, cost, stopping criteria and selection safeguards before executing; preserve earlier results and test-exposure records.

Do not treat a split table, footnote, adaptation label or privileged-information group as a cure for unfairness. Such labels disclose conditions; they do not establish a matched comparison. If the gap truly cannot be resolved, state the specific blocker and permissible claim, retain the adverse evidence and clearly separate unmatched results. Do not fabricate missing values or extend an already answered question indefinitely.

## Design high-value tests
Choose tests that distinguish competing explanations rather than maximize experiment count. For multifeature methods, remove coherent groups and refit matched models; disclose remaining indirect dependencies. Distinguish retrained ablations from fixed-model intermediate decompositions. Test coverage, hierarchy and uncertainty appropriate to the claim. Choose a paper method on development evidence, not test ranking.

Verify literature methods and current implementations through primary sources. Confirm that the method solves the user's target task, not a related ego-localization or recognition problem. Do not label a heuristic as an original implementation or claim state of the art from publication date alone.

## Execute without damaging other work
Before starting/resuming, confirm existing process identity, record timestamps/progress, resources and ownership of the task. Avoid duplicate launches and overwrites. Honor user resource constraints and other active jobs. Treat a startup utilization guard differently from an already-running job's normal utilization. Use compact features/streaming where valid; retain reproducibility metadata and avoid unnecessary dense-cache copies. Do not delete irreplaceable data or change security settings without applicable permission.

Preserve failures before repairs. Distinguish numerical optimization fixes from changed objectives, features or data, and record changed budget/tolerances. Do not change scientific acceptance thresholds merely to get a run to pass. Resume only verified missing work.

## Independently verify results
Recompute metrics from predictions and labels where possible. Audit complete planned row/frame coverage, duplicates, missingness, fallback outcomes and denominators. Report failures, not only successful subsets. Separate pooled and class-equal metrics and define tails and units. When eligibility differs, report full coverage and a common eligible subset rather than disguising exclusion as improvement. Do not call a test-fitted oracle a deployable method or mathematical optimum without justification.

Check artifact identity and provenance, but do not mistake hashes for scientific validity or independent replication. Prefer a second reviewer with raw artifacts and minimal task-local context; preserve authorization, resource and scope constraints but do not provide the intended conclusion or suspected answer. Report exactly what was checked and what remains unknown.

## Close the loop
Update only claims and tables supported by verified results. State the next decisive action or concrete blocker. Reuse existing progress notifications, avoid duplicate monitoring, and arrange follow-up only when needed and supported. Do not create indefinite experimental expansion when a bounded test answers the research question.

## Improve from feedback
At the end of each completed revision round, review explicit feedback for transferable lessons and update this skill when ongoing maintenance is authorized and the lesson is validated; record that no update is needed when the feedback is only project-specific or already covered. Keep user acceptance, technical verification and an untested proposal distinct: never promote an unaccepted new figure or draft into a proven successful design rule.

Treat explicit user corrections as evidence about the requested outcome, not proof of a scientific claim. Record the concrete failure and successful correction in the project's private review record. Separate a project-specific choice from a transferable rule. When ongoing skill maintenance is authorized, consolidate transferable rules in this personal skill through the skill-management workflow; otherwise propose an update. Never copy private datasets, manuscript results, credentials, or entire conversations into reusable resources. Do not edit plugin/system skills or custom instructions. Test a revision against a fresh task and a counterexample before treating it as established; preserve the prior skill version through the supported save workflow. Prefer replacing a weak rule to accumulating repetitive cautions.

