# Experiment protocol and audit ledger

Use only fields relevant to the decision. Keep operational details in the private project record. Lite probes still require all four launch checks.

## Preflight Gate (5 minutes)

Before starting or resuming training, inference or a pilot, record the time, workload and four outcomes. Reuse verified inventories for the same release. Distinguish sampled checks from complete validation. If blocked, state what remains unknown and give two safe options for the author. Never open blind outcomes during preflight.

### 1. Coverage and integrity

- Match the official version, split and unit. Report **distinct eligible readable local units / official total** overall and by condition. List missing strata. For a custom study use the declared population. Mark unknown denominators explicitly.
- Check missing, empty or corrupt files, archive membership, anomalous expanded sizes and available checksums. Compare source IDs and fingerprints across splits and variants. Distinguish paired variants from leakage between independent groups.
- Warn immediately on tiny or single-condition coverage. A complete local subset still cannot support a full benchmark claim. Block the full run until coverage and independence are verified. A narrower probe requires a verified subset and authorized scope.

### 2. Write boundaries and hidden caches

Check allowed roots, free space and quotas against expanded inputs, caches, checkpoints and outputs. **Before** package operations, imports, compilation or worker startup, set each active cache variable to a dedicated directory inside the approved project workspace. Scope changes to the job and its children.

| Destination | Example variables when this toolchain applies |
| --- | --- |
| [pip package cache](https://pip.pypa.io/en/stable/cli/pip/) | `PIP_CACHE_DIR` |
| [PyTorch Hub weights](https://docs.pytorch.org/docs/main/hub.html) | `TORCH_HOME` for the default cache root |
| [PyTorch JIT extensions](https://docs.pytorch.org/docs/main/utils/cpp_extension.html) | `TORCH_EXTENSIONS_DIR` |
| [Python temporary files](https://docs.python.org/3/library/tempfile.html) | `TMPDIR`, `TEMP` and `TMP` |

Use the actual stack's documented equivalents. Verify overrides, resolved paths, links and worker inheritance without starting downloads or compilation. Block unauthorized fallbacks and implicit writes to the system volume.

### 3. Peak memory and paging

Budget decoded batches, prefetch queues, worker copies, persistent state and temporary buffers. Check live free memory, concurrent reservations, swap or pagefile pressure and system-volume headroom. Stream or batch large inputs. Reduce prefetch and workers if needed. Hold on unknown headroom or unsafe paging risk. Never rely on expanding the pagefile.

### 4. Runtime and contention

Verify the executable, active virtual environment and core dependency versions. Identify jobs, owners, progress and reservations. For GPU work check live memory usage, free memory, compute utilization and expected peaks immediately before dispatch. Low utilization alone cannot establish availability. Defer conflicts or use a verified permitted alternative. Never preempt other work. Keep launch limits separate from normal running utilization.

## Protocol and continuation record

| Decision | Evidence to retain |
| --- | --- |
| Resume | Latest handoff, branch, authorized operations, protected work, owner, host, progress timestamp, prior artifacts and missing steps |
| Scientific question | Mechanism, rival explanation, discriminating prediction, primary outcome, thresholds, cost and stopping rule |
| Reproduction | Method, implementation, checkpoint, training provenance, data version, preprocessing, target, available inputs, outputs and metric definitions |
| Independence | Parent unit, split membership, shared sources, derived variants, selection history and prior exposure |

Choose the leakage unit that carries shared information, such as a participant or collection event. Different record IDs can share one source. Keep related observations together when independence is required.

For `observed-winner (needs blind test)` record all contenders, locked formula and hyperparameters, freeze time, untouched panel and decision rule. Log access and the zero-tuning verdict, including failures. A revised candidate requires fresh independent evidence.

For distributed work record responsibilities, input provenance and return artifacts. Keep decisions and reasons in the handoff. Report real progress and blockers without duplicate notifications.

## Mechanism review and two options for the author

Trace each anomaly through preprocessing to the method's actual assumptions and endpoint. Independent timestamps can be valid if the method handles asynchronous observations. Verify the implementation and any explicit synchronization requirement.

Report the source, affected count and denominator, missingness, units, subgroup statistic, threshold, direction and magnitude of deviation, overall median and aggregation rule where applicable. Identify unavailable measurements and how to obtain them. Never relax a hard limit.

When pausing, offer exactly two feasible routes. Give each action, required permission, cost, acceptance check and remaining claim. Wait for the author's choice.

| Route | Next step | Boundary |
| --- | --- | --- |
| A. Retain the protocol | Continue under the declared aggregate rule only for a permitted diagnostic exception. Log both outcomes. Otherwise repair a verified defect and recheck, or document a genuine failure. | Preserve the original threshold and outcome. Never override a mandatory subgroup failure. |
| B. Change protocol or data | Select a compatible alternative and predeclare the new population and criteria. Rerun matched arms only after approval and preflight. | Version separately and disclose previous exposure. |

For a resource block, offer two safe preparations, such as verifying a reserved execution window or sizing a streamed workload. Neither authorizes a launch.

## Fairness matrix

Use one row per method. Separate faithful reproductions, adaptations, controls, ablations and privileged references.

| Provenance | Inputs and supervision | Capacity and effort | Evaluation |
| --- | --- | --- | --- |
| Version, reference case, fidelity and changes | Training and deployment inputs, shared features, priors, context and privileged information | Capacity lock or equal tuning budgets, search ranges, trials, seeds, cost, stopping and convergence | Target, split, coverage, exclusions, failures, abstentions, metrics and aggregation |

Protect both sides. Train external methods sufficiently. Forbid extra grid searches or capacity for any single main-table arm. Even with fixed capacity, match selection opportunities. Compare planned and actual effort. Isolate or cross changes in information and optimization before attributing gains.

**Optional domain example only.** For visual localization, relevant inputs may include images, depth, pose, maps or timing. Use each discipline's own measurements. No vision-specific field is mandatory.

## Repair, recompute and report

1. Preserve failed artifacts and exposure. Restore missing units with the smallest authorized repair. Distinguish numerical fixes from changes to objectives, features or data. Record budgets, tolerances, development-only checks, new output identity and protocol differences.
2. Align predictions and labels by verified keys. Reconcile planned units, duplicates, missingness, exclusions and fallbacks. Independently recompute per-group and aggregate values, weights, denominators, units, tails and uncertainty. Explain discrepancies.
3. When authorized, give an independent reviewer raw evidence and the protocol without the desired answer. Hashes establish identity only. List reproduced and unverified metrics.
4. Keep material adverse findings in the paper. For secondary explorations send the **Rebuttal Bank** a reviewer question, conditions, budget difference, verified answer, caveat and source. Keep logs, intermediate files and hashes in the internal engineering record.
