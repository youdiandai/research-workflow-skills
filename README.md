# Research Workflow Skills

[中文说明](README.zh-CN.md) · [MIT license](LICENSE) · [Contributing](CONTRIBUTING.md)

Five interoperable, evidence-led skills for AI-assisted scientific research: literature review, scientific contribution design, experimental validation, manuscript writing, and publication-quality figures.

Research agents can conduct many experiments without answering a meaningful scientific question, or polish a manuscript until its contribution becomes obscured by defensive language. This collection is designed to help researchers make decisions that advance a publishable research argument: discover a testable problem, compare fairly with prior work, verify the evidence, and communicate the result clearly.

## What the skills address

- **Scientific direction:** distinguish a reproducible, important phenomenon from routine engineering improvements; compare plausible explanations and select a decision-changing experiment.
- **Literature:** read the technical evidence, identify closest prior work and transferable mechanisms, and accumulate accurate references and writing material.
- **Experiments:** establish strong runnable external comparisons, adequately trained controls, consistent data and evaluation protocols, and independent result checks.
- **Writing:** present supported contributions with confident, rigorous academic prose; eliminate unnecessary defensive expression and repair the logical continuity of the scientific argument.
- **Figures:** inspect actual figures in closely related leading publications before designing; produce accurate, editable, publication-ready visual explanations, with a [publication visual grammar guide](skills/research-figure-workflow/references/publication-visual-grammar.md) and an optional [Matplotlib style profile](skills/research-figure-workflow/assets/ieee-publication.mplstyle). Preserve approved assets during revisions.

The skills are model-agnostic instruction folders. They operate with an assistant's available tools and are not a guarantee of novelty, experimental success, research integrity, or publication acceptance.

## Skills

| Skill | Use it when you need to… | Main output |
| --- | --- | --- |
| [research-literature-review](skills/research-literature-review/SKILL.md) | Search, read, verify and compare scientific papers | Evidence map, closest prior work, verified references, candidate mechanisms |
| [research-innovation-design](skills/research-innovation-design/SKILL.md) | Find or reassess a scientific question or contribution | Falsifiable hypothesis, alternatives, decision criteria and experiments |
| [research-experiment-audit](skills/research-experiment-audit/SKILL.md) | Design, resume, compare, or independently verify experiments | Runnable comparison, matched protocol, result audit and claim-to-evidence map |
| [evidence-led-manuscript](skills/evidence-led-manuscript/SKILL.md) | Draft, restructure, polish or audit a paper | Coherent contribution-led manuscript, precise empirical claims and revisions |
| [research-figure-workflow](skills/research-figure-workflow/SKILL.md) | Design or revise academic figures and diagrams | Scientifically accurate editable figures, consistent captions and previews |

Each skill is self-contained, with focused resources in `references/` and optional UI metadata in `agents/`. Use one skill for a narrow task, or combine the five for a complete research workflow.

## How the workflow connects

```mermaid
flowchart TD
    A[Literature: evidence and nearest prior work] --> B[Innovation: scientific question and contribution]
    B --> C[Experiments: discriminating tests and fair comparisons]
    C --> D[Manuscript: verified evidence and scholarly narrative]
    C -->|Hypothesis rejected or evidence insufficient| B
    B -->|Missing prior-work evidence| A
    C --> E[Figures: visual evidence and mechanism]
    E --> D
    D -->|Decisive evidence gap| C
```

A workflow stage should change a research decision or complete an authorized deliverable. These are not five mandatory approvals for every task. When evidence is sufficient, proceed without unnecessary re-testing; when a claim fails, revise or close it rather than inventing a stronger narrative.

## Install with Codex

1. Clone or download this repository:

   ```bash
   git clone https://github.com/youdiandai/research-workflow-skills.git
   ```

2. Copy the five individual folders from `research-workflow-skills/skills/` into your Codex personal skills directory: `$CODEX_HOME/skills` or, if unset, `~/.codex/skills`. Keep the folder names, `SKILL.md`, references and agent metadata together. On Windows, the default is `%USERPROFILE%\.codex\skills`.
3. Back up or review any installed copies before replacing them. Reload the assistant's skill inventory or start a new conversation.
4. Invoke a specific skill with `$skill-name` (e.g. `$evidence-led-manuscript`), or let the assistant select an applicable skill.

You can also use the skill folders with an assistant that supports the same `SKILL.md` convention. Exact discovery and invocation behavior depends on the host. The repository includes no executable installer, training code, research data, or model weights. External literature, document, rendering and reference-management tools are optional capabilities; the skills must report unavailable capabilities accurately.

## Example prompts

**A stalled research direction**
> Use $research-innovation-design. Read the existing results and relevant papers. Identify a scientifically meaningful, falsifiable problem, the strongest counterexplanation, and the experiment that would change our decision.

**A fair experimental comparison**
> Use $research-experiment-audit. Check the closest published baseline, data and split, matched inputs and training budget, and recompute results. Distinguish incomplete diagnostics from complete external comparisons.

**A manuscript revision**
> Use $evidence-led-manuscript. Preserve the scientific meaning and verified results. Improve academic confidence, remove unnecessary defensive phrasing, and repair sentence, paragraph, and section continuity. Do not overwrite my original draft.

**A figure revision**
> Use $research-figure-workflow. Produce an editable architecture diagram consistent with the actual method, equations and captions; do not invent modules or measurements.

## Principles

- Scientific value over activity volume. Prefer the most informative feasible work, not simply the cheapest repeated test.
- Evidence before claims. Read original sources, use independent evaluation, preserve material negative findings, and never invent data or citations.
- Strong writing without overclaiming. Be direct about demonstrated strengths; explain real limitations without making the paper defensive.
- Respect author control. Separate scientific restructuring, polishing, audit and layout integration; preserve approved text, figures and result archives unless the author requests changes.
- Maintain reproducibility: record the research decision, sources, protocol, configuration, and evidence, while keeping private project materials outside reusable skills.

See [the narrative review guide](skills/evidence-led-manuscript/references/narrative-review.md) for concrete polishing checks and examples.

## Contributions and license

Feedback, improvements and reproducible examples are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md). Keep real research data, unpublished manuscripts, credentials, private paths and personal conversation logs out of contributions.

The original skill instructions and documentation in this repository are licensed under the [MIT License](LICENSE), an [OSI-approved permissive license](https://opensource.org/license/mit). You may use, copy, modify and redistribute them, including commercially, subject to retaining the copyright and permission notices in copies or substantial portions. No warranty is provided. Separately installed tools and third-party resources remain subject to their own licenses.

