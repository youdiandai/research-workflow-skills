---
name: research-figure-workflow
description: Plan, draw, revise and verify scientific figures, quantitative plots, qualitative panels, graphical abstracts and editable method diagrams. Use for publication design, figure revisions, caption synchronization and consistency with equations and tables.
---

# Build Editable Scientific Figures

## Choose the scope

- **Lite mode** covers a small change to one figure, label precision or caption synchronization. Reuse approved evidence and references. Check the affected panel, shared statistics, notation and manuscript mentions. Leave unrelated figures alone.
- **Full mode** covers a new publication figure, a method diagram redesign or a multi-panel figure set. Plan the visual argument, study relevant examples and validate the complete set at publication size.

Confirm the requested operation and protected material before drawing. For read-only review, report findings and proposed corrections only. For frozen integration, preserve approved image bytes, layout and measurements. Record hashes before and after placement. Change only authorized captions or references in a new copy. Do not search for new designs, redraw, resample or run new inference for integration.

Use [planning-and-review.md](references/planning-and-review.md) for the figure contract and acceptance checks. Keep evidence, identifiers and source files in the private project record.

## Establish the figure contract

Read the actual method, relevant equations, implementation and source evidence. Define the reader, print width, one takeaway per figure, panel purposes, inputs, intermediate quantities and outputs. Distinguish measurements, estimates and conceptual illustrations. Never synthesize scientific measurements or missing observations. Merge or omit a display that only repeats a table unless it reveals a distinct pattern.

Use the requested figure and authoring tools when available. Prefer native vector objects for editable diagrams. Reserve raster imagery for real observations and clearly identified illustrations. Disclose unavailable tools and checks.

## Study references and plan the composition

For new or substantially redesigned publication figures, use [publication-visual-grammar.md](references/publication-visual-grammar.md). Select a small set of closely related papers from suitable journals or conferences, prioritizing the target venue and relevant recent or influential work. Inspect the actual figures and captions in the full text or PDF. Record sources, figure numbers, observed design choices and why each helps answer the scientific question. Mark inaccessible material explicitly. Do not claim to have inspected a figure from its abstract or thumbnail.

Choose an original design based on those observations and the author's approved style. Distinguish venue rules from common practice. Never copy a reference figure or reuse its measurements as project results. Set physical dimensions, typography, panel geometry, encodings and output formats before rendering. The [Matplotlib style profile](assets/ieee-publication.mplstyle) is an optional starting point.

For a complex redesign, compare two low-fidelity arrangements. Choose a reading order that links panels by question, object, variable or color meaning. Build the scientific content first, then refine hierarchy, alignment and whitespace. Preserve essential relationships when simplifying.

## Build from verified evidence

- **Quantitative plots.** Freeze the population, metric, units, denominator, aggregation and unrounded values. Use curves for measured responses, nonnegative grouped bars for counts, stacks for disjoint parts and intervals for uncertainty. Mark meaningful references and zero effects. Distinguish signed changes from absolute errors. Keep comparable axes and color ranges consistent or label differences. Avoid dashboard decoration.
- **Method diagrams.** Trace each arrow and label to a real input, operation or output. Show how the sought quantity is derived. Use recognizable geometry, visible boundaries, routed connections, compact labels and only essential equations. Distinguish the diagnostic probe, deployed method and attribution tool. Keep training-only labels and losses off the inference path. Show frozen and trainable components and their actual dependencies. For other methods draw the real processing steps. Never invent a module or claim accuracy from a diagram.
- **Qualitative comparisons.** Declare the source pool and selection rule. Include improvements and a material failure when available. Retain the full quantitative summary. Illustrative cases cannot establish prevalence. Match corresponding views, scales and valid observations. For spatial data use equivalent crops and masks. Mark missing support explicitly. Separate reference observations from predictions and reconcile the sign of a displayed change with the aggregate result.

## Verify before release

Review scientific accuracy separately from visual quality. Check provenance, units, reference points, coordinate systems, dependencies and eligibility. Inspect every affected panel in the rendered page at intended column width and full resolution. Check fonts, math, color accessibility, axes, legends, spacing, clipping and overlap.

Treat the following four checks as equally important in both modes. Record evidence for each applicable check. Identify missing inputs or untested steps explicitly. Never mark an unresolved check as passed.

1. **Numeric precision.** Use one decimal-place count for value labels within a panel and for the same statistic across panels. Round once from the unrounded source. Retain trailing zeros so integer-looking values match their peers. Keep the underlying data unchanged.
2. **Caption and in-text Diff.** Every redraw or structural change requires a diff for the manuscript caption and every sentence that refers to the figure. Cover panel additions, removals, regrouping, sign changes and legend mappings. Show location, exact original → replacement, reason and proposed or applied status. Report verified unchanged text explicitly. If text is missing, flag the gap. Never deliver a changed figure as synchronized while the prose still describes the old design.
3. **Mathematical notation.** Match figure labels and legends to manuscript equations and table headers. Check variable identity, case, subscripts, superscripts, italic or upright type and vector or matrix boldface. Verify the rendered glyphs as well as the source. Flag conflicts for resolution without silently changing approved text.
4. **Editability.** On a separate test copy in the intended application, edit representative text, lines, nodes, groups and images. Save, close, reopen and render. Inspect the result and deliver a clean source without test marks. A file extension alone proves nothing. If the application is unavailable, inspect source objects and available renders, report the limits and mark native editing untested.

## Deliver the revision

Provide the versioned source, publication preview, evidence record and required text diff. Export PDF or SVG with appropriate fonts and a PNG at the requested resolution where applicable. Supply native editable slides or drawings when requested. Identify embedded raster content accurately. Keep prior versions, distinguish technical checks from author approval and obtain authorization before external delivery.

## Improve from feedback

- Review explicit feedback after each round. Keep author acceptance, technical verification and untested proposals distinct.
- Keep private material out of reusable rules. Test transferable lessons on a fresh task and a counterexample.
- Update only an authorized personal skill, preserving its previous version. Otherwise propose the change or record why none is needed. Leave system and plugin skills and custom instructions untouched.
