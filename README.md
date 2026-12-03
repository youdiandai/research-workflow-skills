# Research Workflow Skills

Five complementary skills for literature research, contribution design, experiments, manuscript writing and editable scientific figures. Instructions and metadata are in English; outputs follow the requested language, including Chinese.

## Skills

| Skill | Purpose |
| --- | --- |
| `research-literature-review` | Search and verify primary literature, synthesize themes and produce accurate references. |
| `research-innovation-design` | Develop meaningful improvements, adaptations and combinations with focused validation. |
| `research-experiment-audit` | Plan, execute and verify comparisons, ablations and reproducible experiments. |
| `evidence-led-manuscript` | Build contribution-led papers from section-to-paragraph plans and verified evidence. |
| `research-figure-workflow` | Plan and review publication-quality scientific figures with editable objects. |

Use the skill relevant to the current question. The five skills cooperate through concise evidence handoffs; they do not require five compulsory stages for every task. They support strong positive scientific presentation without inventing evidence or hiding consequential negative findings.

## Publication-first handoffs

| Stage | Decision it owns | Handoff |
| --- | --- | --- |
| Literature review | What is already done, and what is fairly comparable? | Closest-prior mechanism matrix and external baseline readiness. |
| Innovation design | What would be a publishable contribution, what would refute it, and is it feasible? | Minimum and stretch claims, applicable venue targets, cheap falsification test and stop rule. |
| Experiment audit | Does the external baseline run, is the protocol fair, and do the results support the claim? | Runnable baseline check, matched evaluation and independently checked claim-to-result map. |
| Manuscript | What can the evidence support, and how should it be explained? | Contribution-led paper, with unverified claims sent back to design or experiments. |

Use the figure workflow when visual evidence or an editable method diagram is needed; it is not a separate approval gate. Narrow revisions can consume existing handoffs rather than restarting the workflow.

## Installation

Clone or download this private repository using an authorized account. Copy the five folders inside `skills/` into the skills directory supported by your assistant, retaining each folder name and its `references/` and `agents/` files. For Codex installations using the standard personal directory, this is `$CODEX_HOME/skills`, or `~/.codex/skills` when `CODEX_HOME` is unset. Back up existing folders before replacing an installed version. Reload the assistant's skill inventory as required by your client.

You may install one folder independently or all five together. Invoke a skill by its name, for example `$evidence-led-manuscript`, or allow a compatible assistant to select it automatically. This repository is a collection of skill folders, not an extension-marketplace plugin.

## Dependencies

No Python packages or executable installers are included. The workflows use the tools available in their host: literature search for current evidence, document/rendering tools for manuscript verification, and appropriate editable-vector or presentation tools for figures. Missing capabilities must be reported rather than simulated. Cross-skill references refer to the other folders in this repository; specialist external plugins are optional and are not bundled.

## Maintenance and privacy

Keep reusable methodological lessons here, and retain private manuscripts, results, credentials, dataset paths and execution logs in their project. Changes should preserve prior versions, validate local references and be tested on a relevant task. Publishing or widening repository visibility requires separate authorization.

## Licensing

No open-source license is included. This private collection does not bundle third-party skill source text or default icons of unverified provenance. Choose an explicit license before distributing it as an open-source project.
