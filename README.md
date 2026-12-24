# Research Workflow Skills

[中文说明](README.zh-CN.md) · [MIT license](LICENSE) · [Contributing](CONTRIBUTING.md)

Five skills connect literature review, scientific contribution design, experiment audits, manuscript writing and publication figures. Use one for a focused question or combine them to trace a research claim from prior work to verified results.

## What's new in v2

All five skills offer **Lite** for a local check or revision and **Full** for a systematic review, project decision or complete deliverable. Scope determines how much to check. Permission to edit or run experiments is separate.

| When | What the workflow checks |
| --- | --- |
| Selecting a method | Mark a post-hoc winner `observed-winner (needs blind test)`. Stop tuning on familiar data. Freeze the formula and hyperparameters. Require a [blind pass](skills/research-innovation-design/references/contribution-cards.md) on an untouched holdout or fresh benchmark with zero tuning before adoption or scale-up. |
| Starting or resuming work | The five-minute [Preflight Gate](skills/research-experiment-audit/references/protocol-and-audit.md) checks data coverage and integrity, permitted storage and caches, memory and paging, and runtime and compute conflicts before training, inference or a pilot. Lite probes follow the same checks. |
| Comparing methods | Apply symmetric tuning budgets or a common capacity limit. Give external baselines adequate training. Give every method the same opportunity to tune. Recompute metrics independently. |
| Reviewing an approved draft | [Read-only audits](skills/evidence-led-manuscript/references/audit-and-integration.md) report findings and proposed diffs without rewriting. Frozen integration preserves approved assets. Writing requires its own authorization. |
| Organizing evidence | Keep the paper self-contained, including adverse findings that affect the conclusion. File verified secondary analyses in the [Rebuttal Bank](skills/evidence-led-manuscript/references/paper-planning.md) and execution logs and hashes in the private engineering record. |
| Revising figures | Check decimal precision, editable objects and notation across figures, equations and table headers. Every redraw or structural change includes a [caption and in-text diff](skills/research-figure-workflow/references/planning-and-review.md). |

These model-agnostic instructions depend on the tools available to the assistant. They cannot guarantee novelty, experimental success or publication acceptance.

## Skills

| Skill | Use it when you need to… | Main output |
| --- | --- | --- |
| [research-literature-review](skills/research-literature-review/SKILL.md) | Search, read, verify and compare scientific papers | Evidence map, closest prior work, verified references, candidate mechanisms |
| [research-innovation-design](skills/research-innovation-design/SKILL.md) | Find or reassess a scientific question or contribution | Falsifiable hypothesis, alternatives, decision criteria and experiments |
| [research-experiment-audit](skills/research-experiment-audit/SKILL.md) | Design, resume, compare, or independently verify experiments | Runnable comparison, matched protocol, result audit and claim-to-evidence map |
| [evidence-led-manuscript](skills/evidence-led-manuscript/SKILL.md) | Draft, restructure, polish or audit a paper | Coherent contribution-led manuscript, precise empirical claims and revisions |
| [research-figure-workflow](skills/research-figure-workflow/SKILL.md) | Design or revise academic figures and diagrams | Scientifically accurate editable figures, consistent captions and previews |

For new or redesigned figures, inspect actual figures in relevant papers before choosing a design. See the [publication visual grammar guide](skills/research-figure-workflow/references/publication-visual-grammar.md) and optional [Matplotlib style profile](skills/research-figure-workflow/assets/ieee-publication.mplstyle).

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

Use a stage when it changes a research decision or completes a requested deliverable. Reuse verified evidence and revise or drop unsupported claims.

## Install with Codex

1. Clone or download this repository.

   ```bash
   git clone https://github.com/youdiandai/research-workflow-skills.git
   ```

2. Choose one user-level location. [Codex local discovery](https://learn.chatgpt.com/docs/build-skills) uses `$HOME/.agents/skills`. The [Codex skill installer](https://github.com/openai/skills/blob/main/skills/.system/skill-installer/SKILL.md) uses `$CODEX_HOME/skills` by default, normally `~/.codex/skills` if `CODEX_HOME` is unset. Check your existing setup to avoid duplicate copies.
3. Back up existing versions. Copy each **complete skill folder** directly from `skills/` into the chosen directory. Keep its name, `SKILL.md`, `references/`, `agents/` and any `assets/` together. For example, the figure skill needs its folder intact to find the optional Matplotlib style.
4. Check that the skills appear and restart Codex if needed. Mention a skill by name, such as `$evidence-led-manuscript`, or let the assistant select it.

You can also use the skill folders with an assistant that supports the same `SKILL.md` convention. Exact discovery and invocation behavior depends on the host. The repository includes no executable installer, training code, research data, or model weights. External literature, document, rendering and reference-management tools are optional capabilities. Report unavailable tools accurately.

## Example prompts

**A citation check**
> Use `$research-literature-review` in Lite mode. Verify this citation against the original publication and identify the evidence for the claim.

**A stalled research direction**
> Use `$research-innovation-design`. Read the existing results and relevant papers. Identify a scientifically meaningful, falsifiable problem, the strongest counterexplanation, and the experiment that would change our decision.

**A fair experimental comparison**
> Use `$research-experiment-audit`. Check the closest published baseline, data and split, matched inputs and training budget, and recompute results. Distinguish incomplete diagnostics from complete external comparisons.

**A manuscript revision**
> Use `$evidence-led-manuscript`. Preserve the scientific meaning and verified results. Improve academic confidence, remove unnecessary defensive phrasing, and repair sentence, paragraph, and section continuity. Do not overwrite my original draft.

**A figure revision**
> Use `$research-figure-workflow` in Lite mode. Align label precision and symbols with the paper. Show the caption and in-text changes without editing the approved draft.

## Principles

- Scientific value over activity volume. Choose the feasible test most likely to change the research decision.
- Evidence before claims. Read original sources, use independent evaluation, preserve material negative findings, and never invent data or citations.
- Strong writing without overclaiming. Be direct about demonstrated strengths. Explain real limitations without making the paper defensive.
- Respect author control. Separate scientific restructuring, polishing, audit and layout integration. Preserve approved text, figures and result archives unless the author requests changes.
- Maintain reproducibility. Record the research decision, sources, protocol, configuration, and evidence, while keeping private project materials outside reusable skills.

See [the narrative review guide](skills/evidence-led-manuscript/references/narrative-review.md) for concrete polishing checks and examples.

## Contributions and license

Feedback, improvements and reproducible examples are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Keep real research data, unpublished manuscripts, credentials, private paths and personal conversation logs out of contributions.

The original skill instructions and documentation in this repository are licensed under the [MIT License](LICENSE), an [OSI-approved permissive license](https://opensource.org/license/mit). You may use, copy, modify and redistribute them, including commercially, subject to retaining the copyright and permission notices in copies or substantial portions. No warranty is provided. Separately installed tools and third-party resources remain subject to their own licenses.
