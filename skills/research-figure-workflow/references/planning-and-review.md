# Figure contract and review record

Use only the affected entries for Lite changes. For Full work, track every figure and panel. Keep source identifiers and project evidence private.

## Before editing

Record the authoritative source version, permitted changes, protected assets, intended audience and final print size. Give each figure one scientific message. Map each panel to its evidence, inputs, estimated quantities, outputs and visual encodings. Mark training-only information and conceptual elements.

For examples drawn from observations, keep the full pool, selection rule, eligibility, source transform, per-example effect, valid support and scale limits. Distinguish illustrations from population evidence. Keep any consequential failure case visible.

## Acceptance checks

For each applicable check, record the item inspected, evidence, outcome and any unresolved issue. Mark unavailable checks as unverified. Explain genuine exclusions. All four checks carry equal weight.

### 1. Numeric precision

- Group value labels by panel and by statistical meaning across panels. Choose a supported number of decimal places for the panel and use it consistently for repeated statistics, including the same aggregate mean in different panels.
- Format once from unrounded source values. Preserve trailing zeros when required. Do not mix whole-number formatting with decimal formatting for comparable values. Preserve exact counts and identifiers. If different quantities require incompatible precision, separate their displays clearly.
- Compare rendered labels, units, signs, denominators and rounding against the source and corresponding table. Never change measurements to make labels agree. Flag apparent ties or hidden differences introduced by rounding.

### 2. Caption and in-text Diff

For **every redraw or structural change**, locate the full caption and all in-text references, including references by panel letter or description. Map old to new panel IDs, ordering, grouping, sign conventions, legend keys, axes, units and selection rules. Find obsolete references after deleting or merging panels.

Return one row per affected caption or citing sentence. Include the exact original and proposed wording, even if approved prose is locked. Apply edits only when authorized. The hypothetical example assumes the same counts are now grouped by condition.

| Location | Original → replacement | Evidence | Status |
| --- | --- | --- | --- |
| Figure caption | “Bar direction distinguishes conditions.” → “Grouped bars distinguish conditions by fill.” | Revised grouping and legend | Proposed |
| Results, citing sentence | “Compare bars on opposite sides of zero.” → “Compare the two fills within each group.” | Updated nonnegative count axis | Proposed |

If a checked sentence still fits, mark it unchanged and explain why. If no reference exists, report the search scope. If the manuscript is unavailable, request the relevant text and mark synchronization pending. Never invent an original sentence or claim completion without checking the text.

### 3. Mathematical notation

Use one row per symbol in the private record. Compare its meaning and printed form across the figure, legend, caption, manuscript equation and table header. Check exact variable name, case, italic versus upright type, bold vectors and matrices, indices, accents and units. Verify the exported glyphs at print size. Resolve font substitutions and flag conflicting conventions before changing protected material.

### 4. Native editability

Work on a disposable copy. Edit representative text, annotations, connectors, shapes, groups and images in the requested application. Save, close, reopen and inspect the render. Verify that objects remain individually editable and linked correctly. If clipping fails, use cropped source imagery with native annotations where appropriate. Keep the clean original. Report source inspection separately from a completed native round trip.

## Integration and final render

- Trace the reading path and each dependency from input to output. Check matching objects across views, training and deployment boundaries, units, support masks and the sign of changes.
- Inspect typography, alignment, contrast, legibility, fonts and clipping in the actual publication layout. Distinguish scientific review, visual review and author approval.
- For frozen integration, compare source and embedded figure bytes and verify original asset hashes before and after placement. Preserve layout and underlying data. Report any conversion or recompression. Keep proposed text changes separate from applied edits.
- Record the delivered version, unresolved issues and verification evidence. Retain earlier versions and remove all test marks from deliverables.
