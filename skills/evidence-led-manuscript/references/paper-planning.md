# Paper planning and evidence placement

Use the full plan for authorized drafting or restructuring. For a Lite edit, use only the affected entries. In an audit, report gaps without filling them in the approved paper.

## Plan from the question

Start with the unmet need, the closest prior work, what changes and the benefit supported by evidence. Distinguish the scientific task from the categories present in a particular sample. Credit inherited ideas and explain why an adaptation matters.

| Plan | Record before drafting |
| --- | --- |
| Claim | Precise proposition, scope, evidence source, strongest counterevidence, unresolved test and permissible conclusion |
| Experiment group | Question, competing explanation, comparator, matched inputs and budget, coverage, result and decision |
| Gap repair | Missing evidence, feasible authorized action, resources, stopping criterion and unresolved blocker |
| Section and subsection | Reader's question, supporting comparison, answer and link to the next question |
| Paragraph | Proposition, evidence, interpretation and transition. Identify background, mechanism, result or interpretation as its main function. |
| Figure or table | One takeaway, source, comparison groups, placement, caption purpose and distinct value |

Keep external methods, adaptations, shared-input controls, ablations and privileged references distinct. Record the algorithm separately from the implementation version. A control sharing the proposed inputs can test a mechanism without establishing independent novelty.

## Component roles and signposting

When several tools appear, distinguish their roles in the abstract, introduction and at each section transition. State which role is active, what question it answers and where a tool changes roles. Never imply that deployment requires an analysis-only step.

| Role | Question it answers | Boundary to state |
| --- | --- | --- |
| Diagnostic probe | Where does the proposed mechanism operate? | Used only to locate or investigate the mechanism. Excluded from deployment. |
| Final deployable method | What produces the usable output? | Name the required inputs and operations available in use. |
| Attribution or decomposition tool | Which factors account for an observed difference? | Identify the controlled comparison and its limits. Separate analysis from operational output. |

End the introduction with a short roadmap that connects the sections by question. Open each core section with 2–3 sentences. First recall the relevant finding or premise, then state the question and how the section addresses it.

- In **Methods**, connect the gap to a design requirement and explain the proposed mechanism.
- In **Experiments**, turn the mechanism's prediction into a comparison that distinguishes rival explanations.
- In **Discussion**, start from the observed pattern and ask what it implies, where it holds and what remains unresolved.

## One account of the study population

When there are multiple splits or sampled subsets, put **one consolidated table at the start of Experimental setup**. Give each population a stable label and use it in every result, caption and denominator. Use one row per split or subset.

| Label and parent population | Selection rule and exclusions | Unit and eligible count | Evaluated count and denominator | Overlap or independence | Purpose and linked results |
| --- | --- | --- | --- | --- | --- |
| Use the same label throughout | Define eligibility and sampling | Count distinct units | Explain missing or failed cases | Identify shared units | State which question uses this population |

Reconcile counts with the verified source. Explain changes in coverage, weighting and aggregation. Never sum overlapping groups as independent observations or switch denominators silently. Flag missing counts rather than estimating them.

Summarize routine cleaning, calibration checks and annotation corrections in the setup. Group sizes and settings under implementation details. Reserve the core method and first scientific finding for the research question. If an exclusion or correction affects interpretation, explain its effect alongside the result.

## Where to keep research records

Ask whether omitting an item would change a reader's assessment of the claim, fairness, reproducibility or limitations.

| Destination | What belongs there | What to retain |
| --- | --- | --- |
| Self-contained main text | Everything needed for that assessment, including adverse evidence and essential qualifications | Claim, mechanism, principal comparison, population, definition, result and interpretation |
| Rebuttal Bank | Verified but secondary ablations, high-capacity tuning controls or sensitivity diagnostics that distract from the main argument | Likely reviewer question, concise answer, comparison conditions, result, caveat and pointer to the verified source |
| Internal engineering log | Execution and reproduction records | Run logs, script and asset hashes, configuration, failed attempts, intermediate outputs and source versions |

Keep the Rebuttal Bank separate from execution logs. A sensitivity check that leaves the conclusion intact may stay in the bank. If it reverses the conclusion under relevant conditions, disclose it in the main text and revise the claim within authority. Retain both records. Never defer a decisive missing comparison to reviewer questions.

Keep supplements exceptional. For each required or indispensable item, state its purpose, check its main-text reference and remove duplication. Preserve underlying research records and essential reproduction instructions.

## Full revision sweep

Track terms, symbols, units, first uses, equations and display labels alongside method, data, split and evaluation versions. Trace each changed assumption or result through the abstract, methods, figures, tables, captions, discussion and conclusion. Verify agreement against the original evidence, then read and inspect the rendered paper as a whole.
