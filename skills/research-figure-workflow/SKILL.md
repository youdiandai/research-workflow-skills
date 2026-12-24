---
name: research-figure-workflow
description: Plan, build, review and deliver publication-quality scientific figures with editable objects. Use for method diagrams, graphical abstracts, scientific workflow figures, figure redesign, or feedback that figures are simplistic, disconnected, inaccurate or difficult to edit in PowerPoint/Visio/SVG.
---

# Build Editable Scientific Figures

## Establish the figure contract
Read the actual method, relevant equations/code and available imagery before drawing. Identify the one message each figure must communicate, its reader, intended publication size, known inputs, unknown outputs, evidence and conceptual elements. Read requested figure skills and applicable presentation/vector tooling guidance; state any unavailable workflow rather than pretending to execute it. Prefer native vector authoring for editable diagrams; use raster generation only for appropriate illustration assets, never scientific measurements.

Use [planning-and-review.md](references/planning-and-review.md) to record the design contract and acceptance checks. Keep private project evidence in the project, not in this skill.

## Work through staged design
1. **Plan meaning.** Assign each panel/object a purpose and evidence source. Show what is observed, inferred and returned. Distinguish a conceptual sketch from measured results. Do not decorate an unclear scientific argument.
2. **Choose composition.** Produce two low-fidelity arrangements when redesigning a complex figure. Select one coherent reading path before polishing. Link panels through the same target, variable, crop or color semantics; avoid unrelated cards. Preserve style choices the user already accepted.
3. **Build modules.** Develop real imagery, geometry and core mechanism separately. Choose recognizable, correctly oriented objects. Inspect candidate samples for visual clarity using declared selection criteria, not only favorable performance. Match corresponding data views and provenance (for example RGB/depth crops in vision); never fabricate scientific detail.
4. **Integrate logic.** Make the proposed mechanism prominent. Show all actual inputs and their destinations. For learned methods, separate training-only labels/loss from inference and connect both to the same learned component; for non-learning methods, show their actual calibration, processing or analysis stages instead. Derive arrows and computation order from the implementation. Do not invent a network or loss. Limit displayed formulas to those needed to understand the mechanism; move derivations to the text.
5. **Review science and design separately.** Verify coordinate frames, units, depth/distance definitions, reference points, arrows and train/test boundary. Then inspect hierarchy, balance, whitespace, legibility, overlap and color accessibility at intended paper size. Empty space is not fixed by adding decorative objects; complexity is not fixed by deleting essential relationships.
6. **Test editability.** Open a new-version source in the intended application. Edit representative text, line, node/group and image; save, close and reopen a QA copy. Render it and inspect. A PPTX/VSDX extension or a flattened image is not proof of editability. If clipping/embedded SVG fails, use pre-cropped raster assets plus native vector annotations. Preserve clean originals, remove QA marks and verify the delivered file. If the target application is unavailable, perform source-object/structure checks and rendering with available tools, identify which checks passed, and explicitly mark native application edit/save/reopen as untested rather than blocking all useful delivery.
7. **Deliver precisely.** Provide the verified editable source and publication preview, identify limitations and changed sections, and distinguish technical verification from user aesthetic approval. Do not overwrite earlier versions or resend externally without authorization.

## Publication evidence and revision boundaries
- Determine whether the assignment is figure design, redesign, or integration of an approved figure. For integration, preserve the accepted image bytes, layout and underlying data; change only requested captions or references. Record hashes before and after. Do not regenerate results or imagery simply to refresh a package.
- For quantitative panels, freeze the exact measured population, metric definition, units and aggregation. Keep comparable panels on the same color scale and axes or explicitly label the difference; distinguish signed improvement from absolute error. Use valid reference masks, not interpolated or invented measurement support.
- For qualitative examples, state the selection rule (e.g. illustrative successes across varied conditions and a representative failure) and the underlying pool; retain the complete pool and quantitative summary. Never let a curated montage imply population-level improvement. Use matching views, unique column semantics and a readable shared legend. A figure is not a substitute for the full comparison.
- In editable method figures, trace every label and arrow to a real object or computation. Check for dangling pointers, empty destinations, mismatched symbols, and disconnected training/inference paths. Verify native objects, fonts and rendered exports separately. Use a new version for changes; sync caption, references and data provenance as one revision.

## Avoid recurring failures
- Show geometric planes with visible boundaries and labels that unambiguously point to them.
- Show the sought quantity and the transformation from intermediate prediction to final output; remove unexplained auxiliary points.
- Use authentic visual anchors rather than ambiguous generic vehicles or ornate AI imagery.
- For learned methods, make training a coherent part of the figure, not a pasted-on strip. Never route ground truth through inference.
- Prefer routed connections and grouped input families to many crossing wires. Preserve dependency truth when simplifying.
- Keep captions synchronized with panel names, symbols and actual content. Do not claim a diagram demonstrates improved accuracy without evidence.

## Improve from feedback
At the end of each completed revision round, review explicit feedback for transferable lessons and update this skill when ongoing maintenance is authorized and the lesson is validated; record that no update is needed when the feedback is only project-specific or already covered. Keep user acceptance, technical verification and an untested proposal distinct: never promote an unaccepted new figure or draft into a proven successful design rule.

Treat explicit user corrections as evidence about the requested outcome, not proof of a scientific claim. Record the concrete failure and successful correction in the project's private review record. Separate a project-specific choice from a transferable rule. When ongoing skill maintenance is authorized, consolidate transferable rules in this personal skill through the skill-management workflow; otherwise propose an update. Never copy private datasets, manuscript results, credentials, or entire conversations into reusable resources. Do not edit plugin/system skills or custom instructions. Test a revision against a fresh task and a counterexample before treating it as established; preserve the prior skill version through the supported save workflow. Prefer replacing a weak rule to accumulating repetitive cautions.

